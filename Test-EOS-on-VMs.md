#### Obtain a VM.
Provide your SSH public key (or GitHub key) to Allan. e.g. `curl https://api.github.com/users/allanrogerr/keys`
You will then be provided an SSH command to connect to the VM by NodePort e.g. `ssh ubuntu@a.b.c.d -p 3xxxx`.
You will also be provided a NodePort and Route to connect to the EOS service that you will create at the end of these steps

#### Connect to the VM - Prerequisite scripts
On the VM, run the following:
```
### Kind
sudo curl -L "https://kind.sigs.k8s.io/dl/v0.23.0/kind-$(uname)-amd64" -o /usr/local/bin/kind && sudo chmod +x /usr/local/bin/kind
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash
sudo install -o root -g root -m 0755 kustomize /usr/local/bin/kustomize

### Kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

### Docker
sudo apt-get update
sudo apt-get install -y docker.io make npm
sudo groupadd docker
sudo usermod -aG docker ubuntu
newgrp docker
```

#### Create an SSH key and install on GitHub
Follow the instructions on GitHub: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

#### Install kind cluster
Download the following and run `kind create cluster --config kind-config-x4.yaml --name eos`
```
https://github.com/miniohq/eos-controller/blob/master/testing/kind-config-x4.yaml
```
```
Creating cluster "eos" ...
 ✓ Ensuring node image (kindest/node:v1.30.0) 🖼 
 ✓ Preparing nodes 📦 📦 📦 📦 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
 ✓ Joining worker nodes 🚜 
Set kubectl context to "kind-eos"
You can now use your cluster with:

kubectl cluster-info --context kind-eos

Have a question, bug, or feature request? Let us know! https://kind.sigs.k8s.io/#community 🙂
```

#### Clone the repo and install eos
```
mkdir -p ~/github && cd ~/github
git clone git@github.com:miniohq/eos-controller.git
kubectl apply -k ~/github/eos-controller
```
```
Cloning into 'eos-controller'...
The authenticity of host 'github.com (140.82.116.4)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
remote: Enumerating objects: 46111, done.
remote: Counting objects: 100% (5895/5895), done.
remote: Compressing objects: 100% (1657/1657), done.
remote: Total 46111 (delta 4373), reused 5393 (delta 4116), pack-reused 40216 (from 1)
Receiving objects: 100% (46111/46111), 54.99 MiB | 20.60 MiB/s, done.
Resolving deltas: 100% (36161/36161), done.

namespace/eos created
serviceaccount/eos-controller-sa created
clusterrole.rbac.authorization.k8s.io/eos-controller-sa-role created
clusterrolebinding.rbac.authorization.k8s.io/eos-controller-sa-binding created
service/eos-controller created
service/eos-controller-hl created
statefulset.apps/eos-controller created
```

#### Setup NodePort to expose console
```
kubectl patch service -n eos eos-controller -p '{"spec":{"ports":[{"name": "http","port": 8444,"targetPort": 8444,"protocol": "TCP","nodePort":30080},{"name": "control-plane","port": 7899,"targetPort": 7899,"protocol": "TCP","nodePort":30081}],"type": "NodePort"}}'
```

#### Access the Route previously created using e.g. 
https://eos-allan-1-vm-images.apps.openshift.min.dev
<img width="1722" alt="image" src="https://github.com/user-attachments/assets/5fa439af-aac5-4824-8cdb-a0b58ea3b395">

