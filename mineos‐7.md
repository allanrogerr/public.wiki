See https://github.com/allanrogerr/public/wiki/kes-walkthru-(bare-metal-minio%E2%80%90kes%E2%80%90vault) for initial setups

### After kes-walkthru

#### Kill KMS process
```
pkill vault
```
```
==> Vault shutdown triggered
2024-04-10T21:50:52.295Z [INFO]  core: marked as sealed
2024-04-10T21:50:52.295Z [INFO]  core: pre-seal teardown starting
2024-04-10T21:50:52.295Z [INFO]  rollback: stopping rollback manager
2024-04-10T21:50:52.296Z [INFO]  core: pre-seal teardown complete
2024-04-10T21:50:52.296Z [INFO]  core: stopping cluster listeners
2024-04-10T21:50:52.296Z [INFO]  core.cluster-listener: forwarding rpc listeners stopped
2024-04-10T21:50:52.683Z [INFO]  core.cluster-listener: rpc listeners successfully shut down
2024-04-10T21:50:52.684Z [INFO]  core: cluster listeners successfully shut down
2024-04-10T21:50:52.684Z [INFO]  core: vault is sealed
```

#### Wait for eviction (default 30 secs)

#### Attempt to restart minio. Observe failure
```
ubuntu@kes-minio:~$ mc admin service restart minio
Restart command successfully sent to `minio`. Type Ctrl-C to quit or wait to follow the status of the restart process.
┌────────────────┬────────┐
│ HOST           │ STATUS │
├────────────────┼────────┤
│ 127.0.0.1:9000 │ ✔      │
└────────────────┴────────┘

...!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
```

***

Fix
#### Install go
```
cd ~ && mkdir go && cd go && wget http://go.dev/dl/go1.21.9.linux-amd64.tar.gz && sudo rm -rf /usr/local/bin/go && sudo tar -C /usr/local/bin -xzf go1.21.9.linux-amd64.tar.gz 
/usr/local/bin/go/bin/go version 
```


#### Compile and install new version of minio
```
sudo apt-get install git -y 
cd ~ && mkdir github -p && cd github && git clone http://github.com/allanrogerr/minio.git && cd minio && git checkout cache-kms-master-key
CGO_ENABLED=0 /usr/local/bin/go/bin/go build -tags kqueue -trimpath -o minio 
```

#### Start vault server
```
sudo setcap cap_ipc_lock=+ep $(readlink -f $(which vault))
vault server -config vault-config.json > out.log &
tail -f out.log
```

#### Unseal Vault Server
```
vault status
vault operator unseal 3JR9AKcJG53S6OGhs6g5g67cs4R2rSbb/oApOobwZEp4
vault operator unseal RlqgGI+mrUNR7883UzdVsyzT4jeLhRajBTXBb64y+MUb
vault operator unseal KfmtXtXagOSCpjDDCAQS+HMBVB/N8idpKeleuUs0YrKd
vault status
```

#### Start KES Server
```
pkill kes
./kes server --config config.yml > out.log &
tail -f out.log
```

#### Restart minio
```
pkill minio 
cd ~
MINIO_KMS_KES_ENDPOINT=https://10.214.226.181:9073 \
MINIO_KMS_KES_KEY_NAME=minio-key \
MINIO_KMS_KES_CAPATH=public.crt \
MINIO_KMS_KES_CERT_FILE=client.crt \
MINIO_KMS_KES_KEY_FILE=client.key \
CI=on \
~/github/minio/minio server /tmp/data --certs-dir ~/.minio/certs --address :9000 --console-address :9090 > out.log &
tail -f out.log
```

#### Kill KMS process
```
pkill vault
```
```
==> Vault shutdown triggered
2024-04-10T21:50:52.295Z [INFO]  core: marked as sealed
2024-04-10T21:50:52.295Z [INFO]  core: pre-seal teardown starting
2024-04-10T21:50:52.295Z [INFO]  rollback: stopping rollback manager
2024-04-10T21:50:52.296Z [INFO]  core: pre-seal teardown complete
2024-04-10T21:50:52.296Z [INFO]  core: stopping cluster listeners
2024-04-10T21:50:52.296Z [INFO]  core.cluster-listener: forwarding rpc listeners stopped
2024-04-10T21:50:52.683Z [INFO]  core.cluster-listener: rpc listeners successfully shut down
2024-04-10T21:50:52.684Z [INFO]  core: cluster listeners successfully shut down
2024-04-10T21:50:52.684Z [INFO]  core: vault is sealed
```

#### Attempt to restart minio. Observe success
```
ubuntu@kes-minio:~$ mc admin service restart minio
Restart command successfully sent to `minio`. Type Ctrl-C to quit or wait to follow the status of the restart process.
┌────────────────┬────────┐
│ HOST           │ STATUS │
├────────────────┼────────┤
│ 127.0.0.1:9000 │ ✔      │
└────────────────┴────────┘

...!
Restarted `minio` successfully in 566 milliseconds
```

#### Note
* MinIO starts and decrypts its IAM data using the key MINIO_KMS_KES_KEY_NAME. Therefore, KES has to fetch the key from the KMS backend (if not cached already). 

* After some time KES evicts the key MINIO_KMS_KES_KEY_NAME from the cache since its not used by MinIO. 

* The KMS becomes temp. unavailable (network issue, maintance etc.) 

* MinIO gets restarted. This now fails because KES cannot find the MINIO_KMS_KES_KEY_NAME in its cache and it also cannot fetch it from the KMS backend because the KMS is not available.

* This fix tests for the ability to encrypt and decrypt using the cached KMS key in KES. If this is in place, then MinIO is OK to startup.

***

### Tests - Modify the KES configuration
#### Considering
```
cache:
  # Cache expiry specifies when cache entries expire.
  expiry:
    # Period after which any cache entries are discarded.
    # It determines how often the KES server has to fetch
    # a secret key from the KMS.
    #
    # If not set, KES will default to an expiry of 5 minutes.
    any: 30s
    # Period after which all unused cache entries are discarded.
    # It determines how often "not frequently" used secret keys
    # must be fetched from the KMS.
    #
    # If not set, KES will default to an expiry of 30 seconds.
    unused: 5s
    # Period after which any cache entries in the offline cache
    # are discarded.
    # It determines how long the KES server can serve stateless
    # requests when the KMS key store has become unavailable -
    # for example, due to a network outage.
    #
    # If not set, KES will disable the offline cache.
    #
    # Offline caching should only be enabled when trying to
    # reduce the impact of the KMS key store being unavailable.
    offline: 60s
```

#### Test 0
```
cache:
  expiry:
    any: 30s
    unused: 5s
    offline: 60s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 30s and before 60s
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/22a7f6f4-f6aa-4e31-921a-e1a9a03fccab">

* Observe minio starts up
![image](https://github.com/allanrogerr/public/assets/16472240/23d11ee2-a9d5-4e12-b5d9-eeee9370d4e2)

* Validate existing minio encrypted data is accessible
<img width="1727" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/7515ef9d-e402-4b01-b890-153aa24c7e96">

* Validate new minio encrypted data is uploadable and accessible
<img width="1727" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/20c1ce7f-409d-4d57-9a65-bfdb6b0d5107">

* Validate encryption can be removed and new minio data is uploadable and accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ad227243-3efa-4dde-9bcd-3949f33c8084">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/32557eef-df03-4b8b-80fd-223080d054cc">


#### Test 1
```
cache:
  expiry:
    any: 30s
    unused: 5s
    offline: 60s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 60s
* Observe minio does not start up because offline was specified and exceeded
![image](https://github.com/allanrogerr/public/assets/16472240/0d94fec9-6259-4baa-a6e7-03bb49d04736)


#### Test 
Caveat - if KES runs DeleteAll against its cache while the KMS is still online and before it detects the KMS offline (it checks every `10s`) (see `any: 60s`), then the cache is lost and MinIO will not be able to start up. It is a race condition. Therefore `any` should be kept as high as possible to minimize this risk.
Similarly `unused` is not used when the KMS is detected offline.
In the below specific case, although `unused` is no specified, it takes a default of 30s.
```
cache:
  expiry:
    any: 600s
    offline: 600s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 60s and before 120s
* Observe minio starts up
* Validate existing minio encrypted data is accessible
* Validate new minio encrypted data is uploadable and accessible
* Validate encryption can be removed and new minio data is uploadable and accessible


#### Test 2
````
cache:
  expiry:
    any: 30s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 60s
* Observe minio starts up
* Validate existing minio encrypted data is accessible
* Validate new minio encrypted data is uploadable and accessible
* Validate encryption can be removed and new minio data is uploadable and accessible


#### Test 3 (no cache)
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 60s
* Observe minio starts up
* Validate existing minio encrypted data is accessible
* Validate new minio encrypted data is uploadable and accessible
* Validate encryption can be removed and new minio data is uploadable and accessible


