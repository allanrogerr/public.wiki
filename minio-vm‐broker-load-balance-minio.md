# This walkthru explains how to get minio working on a load balanced multinode multidrive system using vm-broker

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

***

### Run minio
On the first instance run the following:
```
MINIO_CI_CD=1 MINIO_SERVER_URL="https://test.lab.min.dev:9000" ./minio server https://127.0.0.1/tmp/data https://test1.lab.min.dev:9000/tmp/data  --address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs
```

On the second instance run the following:
```
MINIO_CI_CD=1 MINIO_SERVER_URL="https://test.lab.min.dev:9000" ./minio server https://test0.lab.min.dev/tmp/data https://127.0.0.1/tmp/data  --address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs
```

***

### Create a load balancer
Go to Instances > Load Balance Instances +
Input the name **test**. Click **Create**
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/8e99fff6-237d-4039-9bae-16679a381092">

***

### Observe the load balancer URL.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/22fa77be-34cb-4375-8b24-3b0a16f61097">

***

### Navigate to the load balanced minio console. Login with the credentials specified when running minio.
**https://test.lab.min.dev:9090/login**
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/63a63427-1b88-4db8-9590-20dd8c53b761">
