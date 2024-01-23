### Steps

#### Create a kubernetes cluster such as in https://github.com/allanrogerr/public/wiki/vm-broker-vanilla-k8s-cluster-on-multiple-instances,-same-node
#### SSH into control plane
```
ssh -p 20029 ubuntu@65.49.37.23 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
```

#### Persist sessions after logout
```
loginctl enable-linger ubuntu
```

#### Clone operator
```
cd ~
git clone https://github.com/allanrogerr/operator.git
cd operator && git checkout master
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

#### Install nvm
```
sudo apt-get install nodejs -y
sudo apt-get install npm -y
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
source ~/.bashrc
nvm install && nvm use && sudo npm install -g yarn
```

#### Install podman on each node. Push newly compile operator to docker
```
sudo apt-get install podman -y
sudo apt-get install podman-docker -y

podman run -d -p 5000:5000 --restart always --name registry registry:2
```

Note: make local registry insecure e.g. in `/etc/containers/registries.conf` on each node
set 
```
[[registry]]
insecure=true
location="10.62.75.169:5000"
```

```
TAG=minio/operator:noop
mkdir ~/operator/minio-operator
cd ~/operator && make assets && make binary && docker build -t $TAG .
podman tag localhost/minio/operator:noop localhost:5000/minio/operator:noop
podman images
podman push 10.62.75.169:5000/minio/operator:noop --tls-verify=false
podman search 10.62.75.169:5000/ --tls-verify=false
or
curl -X GET http://10.62.75.169:5000/v2/_catalog
```

Add on each node
```
sudo vi /etc/containerd/config.toml
[plugins."io.containerd.grpc.v1.cri".registry.configs]
        [plugins."io.containerd.grpc.v1.cri".registry.configs."10.62.75.169:5000".tls] # edited line
          ca_file = "" # edited line
          cert_file = "" # edited line
          insecure_skip_verify = true # edited line
          key_file = "" # edited line

      [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
        [plugins."io.containerd.grpc.v1.cri".registry.mirrors."10.62.75.169:5000"] # edited line
          endpoint = ["http://10.62.75.169:5000"] # edited line
```

#### Install mc
```
mkdir -p ~/mc && cd ~/mc && rm -rf mc* && wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc && cd ~
```

#### Build & install kubectl-minio plugin
```
cd ~/operator/kubectl-minio
CGO_ENABLED=1 go build --ldflags "-s -w" -trimpath -o ../kubectl-minio
```

#### Set default storage class
```
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
kubectl get storageclass
```

#### Deploy minio
```
~/operator/kubectl-minio/kubectl-minio init --image 10.62.75.169:5000/minio/operator:noop --console-image 10.62.75.169:5000/minio/operator:noop
SA_TOKEN=$(kubectl -n minio-operator get secret console-sa-secret -o jsonpath="{.data.token}" | base64 --decode)
echo $SA_TOKEN
kubectl patch service -n minio-operator console -p '{"spec":{"ports":[{"name": "http","port": 9090,"protocol": "TCP","nodePort":31090}],"type": "NodePort"}}'
```


### Test cases
#### FAIL EXPECTED


Test 0
Summary: As reported by user, Create Console, Expand Console, Decommission pool-0, Expand Console
Create tenant test in namespace myminio using Operator Console UI
Port forward
```
kubectl --namespace myminio port-forward svc/test-hl 9000:9000 --address 0.0.0.0 &
mc/mc alias set operator-1785 http://127.0.0.1:9000 minioadmin minioadmin --insecure
```

# Create PVs for pool-0 and pool-1 - See yaml below
```
kubectl -n myminio delete pv/pv-k8s-0-test-pool-{0..1}-{0..3}
kubectl apply -f ~/pv.yml
```

Expand
Decommission pool-0, and remove from tenant yaml
```
mc/mc admin decommission status operator-1785
mc/mc admin decommission start operator-1785/ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export
mc/mc admin decommission status operator-1785
```

Attempt to expand again
Observe error
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/dac7eb56-b43e-4ae2-aacf-a14a9ce3113e">

Cleanup

```
kubectl delete ns myminio
```



#### PASS EXPECTED

Implement fix
```
cd ~/operator && git checkout improve-poolname-search
cd ~/operator/kubectl-minio
CGO_ENABLED=1 go build --ldflags "-s -w" -trimpath -o ../kubectl-minio
```

Push newly compile operator to docker
```
sudo apt-get install podman -y
sudo apt-get install podman-docker -y
TAG=minio/operator:noop
mkdir ~/operator/minio-operator
cd ~/operator && make assets && make binary && docker build -t $TAG .
podman save minio/operator:noop | sudo k3s ctr images import -
sudo k3s ctr images ls | grep minio/operator:noop
```

#### Deploy minio
```
~/operator/kubectl-minio/kubectl-minio minio init --image localhost/minio/operator:noop --console-image localhost/minio/operator:noop
SA_TOKEN=$(kubectl -n minio-operator get secret console-sa-secret -o jsonpath="{.data.token}" | base64 --decode)
echo $SA_TOKEN
kubectl patch service -n minio-operator console -p '{"spec":{"ports":[{"name": "http","port": 9090,"protocol": "TCP","nodePort":31090}],"type": "NodePort"}}'
```

Test 1
Summary: Create Console, Expand kubectl-minio, Decommission pool-0, Expand Console
```
kubectl delete ns myminio
kubectl create ns myminio
# Create PVs for pool-0 and pool-1 - See yaml below
kubectl -n myminio delete pv/pv-k8s-0-test-pool-{0..1}-{0..3}
kubectl apply -f ~/pv.yml
```

Since volumes are mounted as root by default, on each k8s slave run
```
sudo chgrp -R ubuntu /opt/local-path-provisioner/pvc-*
sudo chown -R ubuntu /opt/local-path-provisioner/pvc-*
sudo chmod -R 777 /opt/local-path-provisioner/pvc-*
ls -la /opt/local-path-provisioner/
```

On k8s master run
```
kubectl -n myminio delete pod/test-pool-0-{0..3}
```

Create tenant manually (in console) with parameters --namespace myminio --servers 4 --volumes 4 --capacity 4Gi --disable-tls
Port forward
```
kubectl --namespace myminio port-forward svc/test-hl 9000:9000 --address 0.0.0.0 &
~/mc/mc alias set operator-1785 http://127.0.0.1:9000 minioadmin minioadmin --insecure
```

Expand with kubectl-minio plugin
```
~/operator/kubectl-minio/kubectl-minio tenant expand test --pool pooltest --servers 4 --volumes 4 --capacity 4Gi --namespace myminio --pool pool-1
~/operator/kubectl-minio/kubectl-minio tenant info test
```

Output
```
POOL	SERVERS	VOLUMES PER SERVER	VOLUMES	CAPACITY PER VOLUME	CAPACITY 
0   	4      	1                 	4      	1.0 GiB            	4.0 GiB 	
1   	4      	1                 	4      	1.0 GiB            	4.0 GiB 	

MinIO Root User Credentials:
MINIO_ROOT_USER="ASLKPXIGZM5GXCIT"
MINIO_ROOT_PASSWORD="OJ3GB4KYPHOBXRICNOU5B3PPHWZ3Y0ZE"
```

Decommission pool-0, and remove from tenant yaml
```
~/mc/mc admin decommission status operator-1785 --insecure
~/mc/mc admin decommission start operator-1785/ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export --insecure
~/mc/mc admin decommission status operator-1785 --insecure
```

Output
```
┌─────┬─────────────────────────────────────────────────────────────────────┬───────────────────────┬────────┐
│ ID  │ Pools                                                               │ Raw Drives Usage      │ Status │
│ 1st │ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export │ 26.1% (total: 21 GiB) │ Active │
│ 2nd │ http://test-pool-1-{0...3}.test-hl.myminio.svc.cluster.local/export │ 26.1% (total: 21 GiB) │ Active │
└─────┴─────────────────────────────────────────────────────────────────────┴───────────────────────┴────────┘
Decommission started successfully for `http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export`.
┌─────┬─────────────────────────────────────────────────────────────────────┬───────────────────────┬──────────┐
│ ID  │ Pools                                                               │ Raw Drives Usage      │ Status   │
│ 1st │ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export │ 26.1% (total: 21 GiB) │ Complete │
│ 2nd │ http://test-pool-1-{0...3}.test-hl.myminio.svc.cluster.local/export │ 26.1% (total: 21 GiB) │ Active   │
└─────┴─────────────────────────────────────────────────────────────────────┴───────────────────────┴──────────┘
```

Expand tenant manually (in console) with parameters --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Edit pool (in console); change Volume Size

Observe pods are all scheduled
```
kubectl -n myminio get pods
```

Output
```
NAME            READY   STATUS    RESTARTS   AGE
test-pool-0-0   2/2     Running   0          75s
test-pool-0-1   2/2     Running   0          75s
test-pool-0-2   2/2     Running   0          75s
test-pool-0-3   2/2     Running   0          75s
test-pool-1-0   2/2     Running   0          21s
test-pool-1-1   2/2     Running   0          21s
test-pool-1-2   2/2     Running   0          21s
test-pool-1-3   2/2     Running   0          21s
```

Console screenshot
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/409d357f-20f3-4260-8ecc-517c774aae81">


Cleanup

```
kubectl delete ns myminio
```


Test 2
- Create kubectl-minio, Expand Console, Decommission 0pool, Expand Console
```
kubectl delete ns myminio
kubectl create ns myminio
# Create PVs for pool-0 and pool-1 - See yaml below
kubectl -n myminio delete pv/pv-k8s-0-test-pool-{0..1}-{0..3}
kubectl apply -f ~/pv.yml
```

Since volumes are mounted as root by default, on each k8s slave run
```
sudo chgrp -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chown -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chmod -R 777 /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
ls -la /opt/local-path-provisioner/
```

On k8s master run
```
kubectl -n myminio delete pod/test-pool-0-{0..3}
```

Create tenant using kubectl-minio
~/operator/kubectl-minio/kubectl-minio tenant create test --namespace myminio --servers 4 --volumes 4 --capacity 4Gi --disable-tls --pool 0pool

Port forward
```
kubectl --namespace myminio port-forward svc/test-hl 9000:9000 --address 0.0.0.0 &
mc/mc alias set operator-1785 http://127.0.0.1:9000 0NWWXMBKG0K3WF445F53 FDBDeYl1G19DuV1e01CDS4mTkjmBmDHHGKTnSCMV --insecure
```

Expand pod on tenant manually (in console) with parameters --pool pool-1 --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Decommission 0pool, and remove from tenant yaml
```
mc/mc admin decommission status operator-1785
mc/mc admin decommission start operator-1785/ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export
mc/mc admin decommission status operator-1785
```

Output
```
```

Expand tenant manually (in console) with parameters --pool pool-1 --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Observe pods are all scheduled
```
kubectl -n myminio get pods
```

Edit pool (in console); change Volume Size

Output
```
NAME            READY   STATUS    RESTARTS   AGE
test-pool-0-0   2/2     Running   0          75s
test-pool-0-1   2/2     Running   0          75s
test-pool-0-2   2/2     Running   0          75s
test-pool-0-3   2/2     Running   0          75s
test-pool-1-0   2/2     Running   0          21s
test-pool-1-1   2/2     Running   0          21s
test-pool-1-2   2/2     Running   0          21s
test-pool-1-3   2/2     Running   0          21s
```

Console screenshot
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/409d357f-20f3-4260-8ecc-517c774aae81">


Cleanup

```
kubectl delete ns myminio
```


Test 3 - as reported by user
Summary: Create Console, Expand Console, Decommission pool-0, Expand Console
```
kubectl delete ns myminio
kubectl create ns myminio
# Create PVs for pool-0 and pool-1 - See yaml below
kubectl -n myminio delete pv/pv-k8s-0-test-pool-{0..1}-{0..3}
kubectl apply -f ~/pv.yml
```

Since volumes are mounted as root by default, on each k8s slave run
```
sudo chgrp -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chown -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chmod -R 777 /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
ls -la /opt/local-path-provisioner/
```

On k8s master run
```
kubectl -n myminio delete pod/test-pool-0-{0..3}
```

Create tenant manually (in console) with parameters --namespace myminio --servers 4 --volumes 4 --capacity 4Gi --disable-tls

Port forward
```
kubectl --namespace myminio port-forward svc/test-hl 9000:9000 --address 0.0.0.0 &
mc/mc alias set operator-1785 http://127.0.0.1:9000 0NWWXMBKG0K3WF445F53 FDBDeYl1G19DuV1e01CDS4mTkjmBmDHHGKTnSCMV --insecure
```

Expand pod on tenant manually (in console) with parameters --pool pool-1 --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Decommission pool-0, and remove from tenant yaml
```
mc/mc admin decommission status operator-1785
mc/mc admin decommission start operator-1785/ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export
mc/mc admin decommission status operator-1785
```

Output
```
```

Expand tenant manually (in console) with parameters --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Edit pool (in console); change Volume Size

Observe pods are all scheduled
```
kubectl -n myminio get pods
```

Output
```
NAME            READY   STATUS    RESTARTS   AGE
test-pool-0-0   2/2     Running   0          75s
test-pool-0-1   2/2     Running   0          75s
test-pool-0-2   2/2     Running   0          75s
test-pool-0-3   2/2     Running   0          75s
test-pool-1-0   2/2     Running   0          21s
test-pool-1-1   2/2     Running   0          21s
test-pool-1-2   2/2     Running   0          21s
test-pool-1-3   2/2     Running   0          21s
```

Console screenshot
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/409d357f-20f3-4260-8ecc-517c774aae81">


Cleanup

```
kubectl delete ns myminio
```


Test 4 
- Create Console, Expand Console, Decommission pool-1, Expand Console
```
kubectl delete ns myminio
kubectl create ns myminio
# Create PVs for pool-0 and pool-1 - See yaml below
kubectl -n myminio delete pv/pv-k8s-0-test-pool-{0..1}-{0..3}
kubectl apply -f ~/pv.yml
```

Since volumes are mounted as root by default, on each k8s slave run
```
sudo chgrp -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chown -R ubuntu /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
sudo chmod -R 777 /opt/local-path-provisioner/pvc-myminio_0-test-pool-*
ls -la /opt/local-path-provisioner/
```

On k8s master run
```
kubectl -n myminio delete pod/test-pool-0-{0..3}
```

Create tenant manually (in console) with parameters --namespace myminio --servers 4 --volumes 4 --capacity 4Gi --disable-tls

Port forward
```
kubectl --namespace myminio port-forward svc/test-hl 9000:9000 --address 0.0.0.0 &
mc/mc alias set operator-1785 http://127.0.0.1:9000 0NWWXMBKG0K3WF445F53 FDBDeYl1G19DuV1e01CDS4mTkjmBmDHHGKTnSCMV --insecure
```

Expand pod on tenant manually (in console) with parameters --pool pool-1 --servers 4 --volumes 4 --capacity 4Gi --namespace myminio --pool pool-1

Decommission pool-1, and remove from tenant yaml
```
mc/mc admin decommission status operator-1785
mc/mc admin decommission start operator-1785/ http://test-pool-0-{0...3}.test-hl.myminio.svc.cluster.local/export
mc/mc admin decommission status operator-1785
```

Output
```
```

Expand tenant manually (in console) with parameters --servers 4 --volumes 4 --capacity 4Gi --namespace myminio

Edit pool (in console); change Volume Size

Observe pods are all scheduled
```
kubectl -n myminio get pods
```

Output
```
NAME            READY   STATUS    RESTARTS   AGE
test-pool-0-0   2/2     Running   0          75s
test-pool-0-1   2/2     Running   0          75s
test-pool-0-2   2/2     Running   0          75s
test-pool-0-3   2/2     Running   0          75s
test-pool-1-0   2/2     Running   0          21s
test-pool-1-1   2/2     Running   0          21s
test-pool-1-2   2/2     Running   0          21s
test-pool-1-3   2/2     Running   0          21s
```

Console screenshot
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/409d357f-20f3-4260-8ecc-517c774aae81">


Cleanup

```
kubectl delete ns myminio
```