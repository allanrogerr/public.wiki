## PR
https://github.com/minio/minio/pull/16584

## Issue
https://github.com/miniohq/engineering/issues/1148

## Description

## Steps to reproduce
1. Generate a 256 bit random key via:
```
cat /dev/urandom | head -c 32 | base64
```
Example response
```
wz83JmWETiDPeoL4jKZNmYkxDIpIdfIDv7eJVxgeNNc=
```

2. Now, set MINIO_KMS_SECRET_KEY like this:
```
export MINIO_KMS_SECRET_KEY=my-minio-key:wz83JmWETiDPeoL4jKZNmYkxDIpIdfIDv7eJVxgeNNc=
```

3. Deploy minio with an old version of console. 
Clone, checkout, build and start old minio
```
git clone https://github.com/minio/minio.git
git checkout master
make build
./minio server --console-address :9091 /tmp/data
```

Clone, checkout, build and start old console
```
git clone https://github.com/allanrogerr/console.git
git checkout master
make console
./console server
```

4. Login to the console and attempt to set the Encryption on a new bucket to SSE-KMS. Observe an error.
<img width="1718" alt="image" src="https://user-images.githubusercontent.com/16472240/217896311-e908116e-4571-4af5-aa1c-7d20236134ec.png">

5. Attempt to add a new encryption key. Observe an error.
<img width="1727" alt="image" src="https://user-images.githubusercontent.com/16472240/217896409-b3323d7d-a8b2-4ad8-8f35-4b5426068c4f.png">


## Fix
1. Clone, checkout, build and start minio
```
git clone https://github.com/allanrogerr/minio.git
git checkout allow-kms-secret-key
make build
./minio server --console-address :9091 /tmp/data
```

2. (If not already done above) Clone, checkout, build and start old console
```
git clone https://github.com/allanrogerr/console.git
git checkout master
make console
./console server
```

3. Attempt to set the Encryption on a new bucket to SSE-KMS. Observe no error.
<img width="1724" alt="image" src="https://user-images.githubusercontent.com/16472240/217898756-3c75db16-bb65-4176-b914-18bbef740384.png">

4. Attempt to add a new encryption key. Observe a meaningful error.
```
MINIO_KMS_SECRET_KEY is configured. Additional keys cannot be configured.
```
<img width="1727" alt="image" src="https://user-images.githubusercontent.com/16472240/217898884-221e0fb0-01be-48ef-903e-b8a3bb827c25.png">

5. Test removing the env variable. Then,
Restart minio. Attempt to set the Encryption on a new bucket to SSE-KMS. Observe a meaningful error.
```
Server side encryption specified but KMS is not configured
```
<img width="1725" alt="image" src="https://user-images.githubusercontent.com/16472240/217908748-43a6321a-bf00-44f9-9aae-68c483798e97.png">

6. Attempt to add a new encryption key. Observe a meaningful error.
```
Server side encryption specified but KMS is not configured
``` 
<img width="1726" alt="image" src="https://user-images.githubusercontent.com/16472240/217908924-a635381b-f58f-491b-bcb1-4cc9ad07d821.png">

7. Attempt to use both configurations
```
ubuntu@minio-kes:~$ export MINIO_KMS_SECRET_KEY=my-minio-key:wz83JmWETiDPeoL4jKZNmYkxDIpIdfIDv7eJVxgeNNc=
ubuntu@minio-kes:~$ minio server data --certs-dir .
ERROR The environment contains "MINIO_KMS_SECRET_KEY" as well as "MINIO_KMS_KES_ENDPOINT": ambigious KMS configuration
```
