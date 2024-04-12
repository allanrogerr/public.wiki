See https://github.com/allanrogerr/public/wiki/kes-walkthru-(bare-metal-minio%E2%80%90kes%E2%80%90vault) for initial setups

### After kes-walkthru using KES configuration:
```
cache:
  expiry:
    unused: 30s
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

#### Wait for eviction (after 30 secs)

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

* After some time KES evicts the key MINIO_KMS_KES_KEY_NAME from the cache since its not used by MinIO. See usage of `.cache.expiry.unused`. 
`.cache.expiry.any` is out of scope since it always purges all cache if KES verifies the KMS to be online. This is a race condition.
`.cache.expiry.offline` is also out of scope since it always purges all cache if KES verifies the KMS is offline. This is a race condition.

* The KMS becomes temp. unavailable (network issue, maintenance etc.) 

* MinIO gets restarted. This now fails because KES cannot find the MINIO_KMS_KES_KEY_NAME in its cache and it also cannot fetch it from the KMS backend because the KMS is not available.

* This fix tests for the ability to encrypt and decrypt using the cached KMS key in KES. It also prevents KES from considering the KMS default key as `unused`. When both points as in place, and the cached key has not been purged due to a race with `.cache.expiry.any` or `.cache.expiry.offline`, then MinIO is OK to startup.

***

### Tests - Modify the KES configuration
#### Test 0
```
cache:
  expiry:
    any: 30s
    unused: 5s
    offline: 60s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket with default key, upload data, kill vault, restart minio after 30s and before 60s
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
* Start vault, verify KES running, start MinIO, create and encrypt bucket with default key, upload data, kill vault, restart minio after 60s
* Observe minio does not start up because offline was specified and exceeded
![image](https://github.com/allanrogerr/public/assets/16472240/0d94fec9-6259-4baa-a6e7-03bb49d04736)


#### Test 2
```
cache:
  expiry:
    unused: 30s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket with default key, upload data, kill vault, restart minio after 30s
* Observe minio starts up
<img width="1157" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/4e4b390d-9b46-464f-bfd3-1571d0ba4990">

* Validate existing minio encrypted data is accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/e3cb82bc-4a73-4c8b-bcd8-698ee7fc8364">

* Validate new minio encrypted data is uploadable and accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/14624cde-f9de-431d-84be-bf87c47504a7">

* Validate encryption can be removed and new minio data is uploadable and accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/47253904-6e1e-488c-8642-54c70a17455d">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/e81ea623-e1c9-4ab9-9700-6a72c63c6b34">


#### Test 3
```
cache:
  expiry:
    unused: 10s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 10s
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/79c23a11-f969-420f-89aa-bd9fb93760f8">

* Observe minio starts up
<img width="1083" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/474f49f1-43a1-48a1-85f6-7334cb892cfa">

* Validate existing minio encrypted data is accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/fcc94b0e-f10c-49e0-a117-67d02c2360b0">

* Validate new minio encrypted data is uploadable and accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/6e9beb0e-3e2c-47ad-84c0-e37514e5eaf4">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/a63b7e78-5e06-4899-ba2c-0ab3438eef73">

* Validate encryption can be removed and new minio data is uploadable and accessible
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/381ae611-863b-4464-b7fd-124e99071b16">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/c17e0b5b-ac93-4826-a10e-c2c7d5f44f3d">



#### Test 4
```
cache:
  expiry:
    unused: 5s
```
* Start vault, verify KES running, start MinIO, create and encrypt bucket, upload data, kill vault, restart minio after 5s
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/481329d6-03ef-4bd2-8275-3a64cc4a085c">

* Observe minio does not start up because KES cache was purged before it could be refreshed by minio
<img width="1081" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/f59236bd-7974-4846-9a09-6e317e7b07f0">
