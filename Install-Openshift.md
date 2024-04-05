#### 1. Login to Openshift with MinIO credentials
https://console.redhat.com/openshift/

#### 2. Navigate to _Clusters_. If a cluster already exists, click _Archive cluster_, then click _Create Cluster_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/06ae136e-a435-4322-8d96-d2534ef750c8">


#### 3. On new screen _Select an OpenShift cluster type to create_, navigate to _Datacenter_ and select the _[Bare Metal (x86_64)]_ as the _Infrastructure provider_ under _Other datacenter options_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/67ac7001-1e57-4c96-979c-a2b972703d7f">


#### 4. On new screen _Create an OpenShift Cluster: Bare Metal_, select _Interactive_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/c27c5daa-4695-48af-8742-bc9c1c4ebcc0">


#### 5. On new screen _Install OpenShift with the Assisted Installer_, enter:
* Cluster name: demo `must be unique`
* Base domain: min.dev `must have certificate to this domain`
* OpenShift version: OpenShift 4.15.5 `must be latest, with no suffix. The presence of a suffix implies an unknown hotfix`
* Hosts' network configuration: Static IP, bridges, and bonds
* All others should be left as default

