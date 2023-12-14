### Steps

#### Create a vm broker instance, `operator-1116`
#### SSH in
```
ssh -p 20055 ubuntu@65.49.37.23 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
```

#### Persist sessions after logout
```
loginctl enable-linger ubuntu
```

#### Clone operator
```
git clone https://github.com/allanrogerr/operator.git
cd operator && git checkout add-plugin-tenant-fields
```

#### Install k3s
```
cd ~
sudo touch /dev/kmsg
curl -sfL https://get.k3s.io | K3S_KUBECONFIG_MODE="644" sh -s - --snapshotter=fuse-overlayfs
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
k3s --version
```

#### Install essential packages
```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install vim -y
sudo apt-get install zip -y
sudo apt-get install make -y
sudo apt install build-essential -y
```

#### Install go
```
cd ~
wget https://go.dev/dl/go1.21.3.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.3.linux-amd64.tar.gz
cat <<EOF >> $HOME/.profile 
export PATH=$PATH:/usr/local/go/bin:~/go/bin
EOF
cat $HOME/.profile 
source $HOME/.profile
go version
```

#### Install nvm (optional - only to ensure nothing else is broken in operator)
```
sudo apt-get install nodejs -y
sudo apt-get install npm -y
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
source ~/.bashrc
nvm install && nvm use && npm install -g yarn
```

#### Install podman. Push newly compile operator to docker (optional - only to ensure nothing else is broken in operator)
```
sudo apt-get install podman -y
sudo apt-get install podman-docker -y
TAG=minio/operator:noop
mkdir ~/operator/minio-operator
cd ~/operator && make assets && make binary && docker build -t $TAG .
podman save minio/operator:noop | sudo k3s ctr images import -
sudo k3s ctr images ls | grep minio/operator:noop
```

#### Build & install kubectl-minio plugin
```
cd ~/operator/kubectl-minio
CGO_ENABLED=1 go build --ldflags "-s -w" -trimpath -o ../kubectl-minio
```

### Test cases
#### PASS EXPECTED
Test 0
```
kubectl delete ns tenant-ns0
kubectl create ns tenant-ns0
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns0 --servers 1 --volumes 1 --capacity 1Gi --enable-host-sharing
~/operator/kubectl-minio/kubectl-minio tenant info myminio
```
Output
```
Tenant 'myminio', Namespace 'tenant-ns0', Total capacity 1.0 GiB

Current status: Initialized
MinIO version: minio/minio:RELEASE.2023-11-15T20-43-25Z
MinIO service: minio/ClusterIP (port 443)
Console service: myminio-console/ClusterIP (port 9443)

POOL	SERVERS	VOLUMES PER SERVER	VOLUMES	CAPACITY PER VOLUME	CAPACITY 
0   	1      	1                 	1      	1.0 GiB            	1.0 GiB 
```

Console screenshot

<img width="924" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/945b93ee-49fb-4dc0-b145-41e3fb44a70c">
<img width="933" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/47cdd968-3c91-441f-b1da-d03b719c44e5">


Cleanup

```
kubectl delete ns tenant-ns0
```

Test 1
```
kubectl delete ns tenant-ns1
kubectl create ns tenant-ns1
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns1 --servers 4 --volumes 8 --capacity 16Gi --enable-host-sharing
```

Output
```
Tenant 'myminio', Namespace 'tenant-ns1', Total capacity 16 GiB

Current status: Initialized
MinIO version: minio/minio:RELEASE.2023-11-15T20-43-25Z
MinIO service: minio/ClusterIP (port 443)
Console service: myminio-console/ClusterIP (port 9443)

POOL	SERVERS	VOLUMES PER SERVER	VOLUMES	CAPACITY PER VOLUME	CAPACITY 
0   	4      	2                 	8      	2.0 GiB            	16 GiB  
```

Console screenshot

<img width="931" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/b10a373b-2d36-4864-ba8e-dae97dd21e5a">
<img width="935" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ba1db692-65d3-4894-94fd-378e22f2b2d2">


Cleanup

```
kubectl delete ns tenant-ns1
```

Test 2

```
kubectl delete ns tenant-ns2
kubectl create ns tenant-ns2
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns2 --servers 4 --volumes 4 --capacity 16Gi --enable-host-sharing 
kubectl delete ns tenant-ns2
```
Cleanup

```
kubectl delete ns tenant-ns2
```

Test 3
```
kubectl delete ns tenant-ns3
kubectl create ns tenant-ns3
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns3 --servers 4 --volumes-per-server 8 --capacity 16Gi --enable-host-sharing 
kubectl delete ns tenant-ns3
```
Cleanup

```
kubectl delete ns tenant-ns3
```

Test 4
```
kubectl delete ns tenant-ns4
kubectl create ns tenant-ns4
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns4 --servers 4 --volumes-per-server 2 --capacity 16Gi --enable-host-sharing 
kubectl delete ns tenant-ns4
```
Cleanup

```
kubectl delete ns tenant-ns1
```

#### Fail EXPECTED
```
kubectl delete ns tenant-ns-fail
kubectl create ns tenant-ns-fail
```

Test 5
```
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns-fail --servers 1 --volumes 1 --capacity 
```

Test 6
```
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns-fail --servers 4 --volumes 8 --capacity -1Gi
```

Test 7
```
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns-fail --servers 4 --volumes 8 --capacity 1
```

Test 8
```
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns-fail --servers 4 --volumes 8 --volumes-per-server 2 --capacity 16Gi
```

Test 9
```
~/operator/kubectl-minio/kubectl-minio tenant create myminio --namespace tenant-ns-fail --servers 4 --volumes 9 --capacity 16Gi
```