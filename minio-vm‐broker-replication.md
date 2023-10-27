### Login
![image](https://github.com/allanrogerr/public/assets/16472240/a298fd9a-d6d0-4d83-870c-cd6b7c1e23ab)

***

## Create instances `source` and `target`
Enable TLS while creating them, or afterwards in `Edit`

<img width="415" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/a7d59e35-2ea7-412d-927c-98cc96bed2df">

or

<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2118c788-f105-4b07-9460-24a019c10be0">

***

## On each instance, download certgen and create certificates
```
cd $HOME
wget https://github.com/minio/certgen/releases/latest/download/certgen-linux-amd64
chmod +x certgen-linux-amd64
./certgen-linux-amd64 -host "127.0.0.1,source.lab.min.dev,target.lab.min.dev"
mv public.crt $HOME/.minio/certs
mv private.key $HOME/.minio/certs
```

***

## On each instance, download and run minio
```
cd $HOME
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
mkdir data
./minio server data --address :9000 --console-address :9090 &
```

***

## On each instance, download and run mc
```
cd $HOME
mkdir mc
cd mc
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
./mc alias set myminio-source https://source.lab.min.dev:9000 minioadmin minioadmin --insecure
./mc alias set myminio-target https://target.lab.min.dev:9000 minioadmin minioadmin --insecure
```

Review setup
```
./mc admin replicate add myminio-source myminio-target --insecure
./mc admin replicate info myminio-source --insecure
./mc admin replicate status myminio-source --insecure
```

***

## Add buckets and content and observe replication
Source
<img width="1475" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/d3f7e69e-7c2a-4ace-9867-6308e94a7ed6">

Target
<img width="1471" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/829b50c6-114d-4bc4-9fff-166f782bdcdd">

***

## Try the same on clusters - create clusters `source`, `jump` and `dest`. Load balance using the ui.
```
_MINIO_REVERSE_PROXY=1 MINIO_CI_CD=1 MINIO_BROWSER_REDIRECT_URL="https://source0.lab.min.dev:9090" MINIO_SERVER_URL="https://source0.lab.min.dev:9000" \
./minio server \
https://source{0...7}.lab.min.dev:9000/tmp/data{1...2} \
--address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs
```
```
_MINIO_REVERSE_PROXY=1 MINIO_CI_CD=1 MINIO_BROWSER_REDIRECT_URL="https://jump0.lab.min.dev:9090" MINIO_SERVER_URL="https://jump0.lab.min.dev:9000" \
./minio server \
https://jump{0...7}.lab.min.dev:9000/tmp/data{1...2} \
--address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs
```
```
_MINIO_REVERSE_PROXY=1 MINIO_CI_CD=1 MINIO_BROWSER_REDIRECT_URL="https://dest0.lab.min.dev:9090" MINIO_SERVER_URL="https://dest0.lab.min.dev:9000" \
./minio server \
https://dest{0...7}.lab.min.dev:9000/tmp/data{1...2} \
--address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs
```

## On a separate instance, download and run mc
```
cd $HOME
mkdir mc
cd mc
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
./mc alias set myminio-source https://source0.lab.min.dev:9000 minioadmin minioadmin
./mc alias set myminio-jump https://jump0.lab.min.dev:9000 minioadmin minioadmin
./mc alias set myminio-dest https://dest0.lab.min.dev:9000 minioadmin minioadmin
```

Review setup
```
./mc admin replicate add myminio-source myminio-jump myminio-dest
```
Output
```
Requested sites were configured for replication successfully.
```

```
./mc admin replicate info myminio-source
```
Output
```
SiteReplication enabled for:

Deployment ID                        | Site Name       | Endpoint                                       | Sync | Bandwidth 
                                     |                 |                                                |      | Per Bucket
f263031e-502a-4638-9a66-aa3f274428df | myminio-dest    | https://dest0.lab.min.dev:9000                 |      | N/A       
1ef46390-8b28-4d63-9e85-7b7d6ae4fbd5 | myminio-jump    | https://jump0.lab.min.dev:9000                 |      | N/A       
d2d9fb4a-2760-4f54-a3fd-7a0d7b43693a | myminio-source  | https://source0.lab.min.dev:9000               |      | N/A    
```

```
./mc admin replicate status myminio-jump
```
Output
```
Bucket replication status:
No Buckets present

Policy replication status:
●  5/5 Policies in sync

User replication status:
No Users present

Group replication status:
No Groups present

Object replication status:
Replication status since 7 minutes 
Summary:
Replicated:    0 objects (0 B)
Queued:        ● 0 objects, (0 B) (avg: 0 objects, 0 B; max: 0 objects, 0 B)
Received:      0 objects (0 B)
```

```
./mc admin replicate status myminio-dest
```
Output
```
Bucket replication status:
No Buckets present

Policy replication status:
●  5/5 Policies in sync

User replication status:
No Users present

Group replication status:
No Groups present

Object replication status:
Replication status since 5 hours 
Summary:
Replicated:    0 objects (0 B)
Queued:        ● 0 objects, (0 B) (avg: 0 objects, 0 B; max: 0 objects, 0 B)
Received:      0 objects (0 B)
```