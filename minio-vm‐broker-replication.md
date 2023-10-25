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

## Try the same on clusters - create clusters `source` and `dest`. Load balance using the ui.
<img width="1351" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/73cecf65-020a-47a7-89f6-208d0e0226a0">

## On an instance in a cluster, e.g. `dest4.lab.min.dev`, download and run mc
```
cd $HOME
mkdir mc
cd mc
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
./mc alias set myminio-source https://source.lab.min.dev:9000 minioadmin minioadmin
./mc alias set myminio-dest https://dest.lab.min.dev:9000 minioadmin minioadmin
```

Review setup
```
./mc admin replicate add myminio-source myminio-dest
./mc admin replicate info myminio-source
./mc admin replicate status myminio-source
```
