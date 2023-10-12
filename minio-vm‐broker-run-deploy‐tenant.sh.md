This walkthru shows how to run minio-operator script `deploy-tenant.sh`
See https://github.com/minio/operator/blob/master/testing/deploy-tenant.sh

Note: First, create an instance using steps in https://github.com/allanrogerr/public/wiki/minio-vm%E2%80%90broker-backup-instance

***

### From the Instance > Summary page, obtain the ssh command, access the instance, set `linger` to preserve long running sessions and reboot
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/13da364d-8aff-428a-ab10-5f7c9a59ed1a">

e.g.
```
ssh -p 30086 ubuntu@65.49.37.22 
loginctl enable-linger ubuntu
sudo reboot -h now
```

### 1. Login and install and verify k3s. e.g. `ssh -p 30086 ubuntu@65.49.37.22`
```
sudo touch /dev/kmsg
curl -sfL https://get.k3s.io | K3S_KUBECONFIG_MODE="644" sh -s - --snapshotter=fuse-overlayfs
sudo journalctl -u k3s.service
```

### 2. Install `docker` (podman)
```
sudo apt-get update
sudo apt-get install -y podman
sudo apt-get install -y podman-docker
sudo apt-get install -y python3-pip
sudo sed -i "s/# unqualified-search-registries.*/unqualified-search-registries\ =\ [\"docker.io\"]/" /etc/containers/registries.conf
pip3 install podman-compose --user --break-system-packages
```

### 3. Install `kind`
```
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### 4. Install `go`
```
cd $HOME && mkdir go && cd go && wget https://go.dev/dl/go1.21.1.linux-amd64.tar.gz && sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.1.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version
```

### 5. Clone and make `minio-operator`
```
git clone https://github.com/minio/operator.git
cd $HOME/operator
make binary
```

### 6. Run `deploy-tenant.sh`
```
GITHUB_WORKSPACE=operator TAG=minio/operator:noop CI="true" SCRIPT_DIR=testing $HOME/operator/testing/deploy-tenant.sh 
```

### 7. While `minio-operator` pods are being checked, open another terminal and run:
```
kubectl patch deployment -n minio-operator minio-operator -p '{"spec":{"template":{"spec":{"containers":[{"name": "minio-operator","image": "localhost/minio/operator:noop","resources":{"requests":{"ephemeral-storage": "0Mi"}}}]}}}}'
kubectl patch deployment -n minio-operator console -p '{"spec":{"template":{"spec":{"containers":[{"name": "console","image":"localhost/minio/operator:noop"}]}}}}'
```

### 8. Validate `minio-operator` pods are running
```
kubectl -n minio-operator get pods
```

### 9. When tenant (e.g. namespace `myminio`) pods are being checked, in the new terminal and run:
```
kubectl patch tenant -n tenant-lite myminio --type='merge' -p '{"spec":{"env":[{"name": "MINIO_BROWSER_LOGIN_ANIMATION","value": "false"}, {"name": "MINIO_CI_CD","value": "true"}]}}'
```

### 10. Validate tenant (e.g. namespace `myminio`) pods are running
```
kubectl -n myminio get pods
```
