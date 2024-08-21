## Obtain a VM.

Provide your SSH public key (or GitHub key) to Allan.
A`curl` command like the following returns a JSON object containing all your configured keys:

```
`curl https://api.github.com/users/myname/keys` 
```

Allan will configure a unique VM with a NodePort, allowing you ssh access to the host and browser access to the EOS console.

For example:

VM:
```
ssh ubuntu@a.b.c.d -p 3xxxx
```

EOS console (installation steps below)
```
https://miniohq-myname-1-vm-images.apps.openshift.min.dev/setup
```

## VM setup

On the VM, install the following tools:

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

### Create an SSH key

Follow the instructions on GitHub to create an SSH key and add it to your account:

[Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Summary (for Linux or macOS):

- `ssh-keygen -t ed25519 -C "your_email@example.com"`
- `eval "$(ssh-agent -s)"`
- `ssh-add ~/.ssh/id_ed25519`

See the linked GitHub docs for additional details, such as using the Apple keychain.
Make sure you can access the `miniohq` organization to clone repositories to the VM.

You can use an existing key if you like, but these are temporary machines so a unique one is better.

### Create a `kind` Kubernetes cluster

Download the following configuration file from the private `eos-controller` repo:

```
https://github.com/miniohq/eos-controller/blob/master/testing/kind-config-x4.yaml
```

Use the configuration file to create a cluster:

```
kind create cluster --config kind-config-x4.yaml --name eos
```

Example output:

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

## Clone the repo and install EOS

The following clones the `eos-controller` repo into a new directory and installs EOS:

```
mkdir -p ~/github && cd ~/github
git clone git@github.com:miniohq/eos-controller.git
kubectl apply -k ~/github/eos-controller/resources/edge/
```

Example output:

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

### Or to apply the latest code, the recreate the NodePort service (https://github.com/allanrogerr/public/wiki/Test-EOS-on-VMs#set-up-nodeport-to-expose-the-console-service)
```
cd ~/github/eos-controller
kubectl delete ns eos
git fetch
kubectl apply -k ./resources/edge/
```

### Set up NodePort to expose the console service

The following command configures a nodePort for accessing the console in a browser:

```
kubectl patch service -n eos eos-controller -p '{"spec":{"ports":[{"name": "http","port": 8444,"targetPort": 8444,"protocol": "TCP","nodePort":30080},{"name": "control-plane","port": 7899,"targetPort": 7899,"protocol": "TCP","nodePort":30081}],"type": "NodePort"}}'
```

### Access the Route provided to connect to the console

In a browser, go to your console URL to access the EOS console.
```
https://<vm-name>-vm-images.apps.openshift.min.dev
```

Example, if your console terminal states `ubuntu@miniohq-allan-1`, then navigate to `https://miniohq-allan-1-vm-images.apps.openshift.min.dev`

<img width="1722" alt="image" src="https://github.com/user-attachments/assets/5fa439af-aac5-4824-8cdb-a0b58ea3b395">