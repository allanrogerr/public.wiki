### Login

<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/67a0acd1-11d2-496d-af88-537a8bff0053">


***

### Create multiple instances on different nodes.

This is important since MinIO cannot create a cluster with minio processes running on the same IP address. Since the Google Cloud DNS resolves each minio host to specific node public IP addresses, then this limits the number of minio processes running in a cluster to the number of available nodes.
This example uses 2 instances.

<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/a09c6669-9ada-4aa2-9849-c6214c909948">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/678ae157-3489-40d9-af17-45bb318f9299">



***

### Login to each instance

Click on each instance record to obtain the ssh command to login
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/852c42da-ebae-49fb-baef-1ee28fb422a0">



***

### Install minio

```
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
```



***

### Install TLS certificates for HTTPS access to lab.min.dev. Note: .dev domains require SSL certificates.
Run the following commands on one of the nodes and copy the certificate and key to `/home/ubuntu/.minio/certs`
See https://min.io/docs/minio/linux/operations/network-encryption.html for additional information.

```
wget https://github.com/minio/certgen/releases/latest/download/certgen-linux-amd64
chmod +x certgen-linux-amd64
./certgen-linux-amd64 -host "127.0.0.1,test0.lab.min.dev,test1.lab.min.dev"
mkdir -p $HOME/.minio/certs/CAs
cp public.crt $HOME/.minio/certs
cp private.key $HOME/.minio/certs
```