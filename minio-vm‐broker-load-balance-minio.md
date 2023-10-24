## This walkthru explains how to get minio working on a load balanced multinode multidrive system using vm-broker

## Create multiple instances.

On minio currently it is important to do this on multiple nodes since MinIO cannot create a cluster with minio processes running on the same IP address on a baremetal system. Since the Google Cloud DNS resolves each minio host to specific node public IP addresses, then this limits the number of minio processes running in a cluster to the number of available nodes.

This example uses a modified minio with overcomes this problem - with 8 minio instances
<img width="1081" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/4efd30a7-b17a-4ebd-8f69-41022117442b">


***

## Install minio on each instance individually or using ansible. Note that /etc/hosts needs to be modified to allow 127.0.0.1 recognize itself as an internet address

```
#!/bin/bash

sudo kill "$(ps aux | grep -v grep | grep "minio" | awk '{print $2}')"

wget https://github.com/minio/certgen/releases/latest/download/certgen-linux-amd64
chmod +x certgen-linux-amd64
./certgen-linux-amd64 -host "127.0.0.1,cluster0.lab.min.dev,cluster1.lab.min.dev,cluster2.lab.min.dev,cluster3.lab.min.dev,cluster4.lab.min.dev,cluster5.lab.min.dev,cluster6.lab.min.dev,cluster7.lab.min.dev"
mkdir -p $HOME/.minio/certs/CAs
cp public.crt $HOME/.minio/certs
cp private.key $HOME/.minio/certs

# Add entry to hosts
sudo tee -a /etc/hosts << EOF
127.0.0.1 cluster2.lab.min.dev #Change on each host
EOF

# Install go
cd $HOME && mkdir go && cd go && wget https://go.dev/dl/go1.21.3.linux-amd64.tar.gz && sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.3.linux-amd64.tar.gz
/usr/local/go/bin/go version

# Install modified minio
sudo apt install git
cd $HOME && mkdir github && cd github && git clone https://github.com/allanrogerr/minio.git && cd minio && git checkout cluster-lxc-containers
CGO_ENABLED=0 /usr/local/go/bin/go build -tags kqueue -trimpath -o minio

# Run minio
_MINIO_REVERSE_PROXY=1 MINIO_CI_CD=1 \
./minio server \
https://cluster{0...7}.lab.min.dev:9000/tmp/data{1...2} \
--address :9000 --console-address :9090 --certs-dir $HOME/.minio/certs > /tmp/minio.log &
```

***


### Create a load balancer
Go to Instances > Load Balance Instances +
Input the name **test**. Click **Create**
<img width="1459" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/1777a45a-6f77-4a21-baa1-6f41341a2a54">
***

### Observe the load balancer URL.
<img width="1453" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/35bd67de-4ec2-4131-aa56-d274177663c0">
***

### Navigate to the load balanced minio console. Login with the credentials specified when running minio.
**https://cluster.lab.min.dev:9090/login**
<img width="1469" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2c8d4d98-4b85-452a-b920-79ae19ea964b">
