#### 1.- Login to Openshift with MinIO credentials
https://console.redhat.com/openshift/

#### 2.- Navigate to _Clusters_. If a cluster already exists, click _Archive cluster_, then click _Create Cluster_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/06ae136e-a435-4322-8d96-d2534ef750c8">


#### 3.- On new screen _Select an OpenShift cluster type to create_, navigate to _Datacenter_ and select the _[Bare Metal (x86_64)]_ as the _Infrastructure provider_ under _Other datacenter options_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/67ac7001-1e57-4c96-979c-a2b972703d7f">


#### 4.- On new screen _Create an OpenShift Cluster: Bare Metal_, select _Interactive_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/c27c5daa-4695-48af-8742-bc9c1c4ebcc0">


#### 5.- On new screen _Install OpenShift with the Assisted Installer_, enter:
* Cluster name: demo `must be unique`
* Base domain: min.dev `must have certificate to this domain`
* OpenShift version: OpenShift 4.15.5 `must be latest, with no suffix. The presence of a suffix implies an unknown hotfix`
* Hosts' network configuration: Static IP, bridges, and bonds
* All others should be left as default

Click next.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/1a8c7a0a-d607-430d-9c6d-e02ba8ce8215">


#### 6.- On new screen _Static network configurations_, under _Network-wide configurations_, select:
* Networking stack type: IPv4
* DNS: 1.1.1.1
* IPv4
> * Machine network: 64.71.151.84/27
> * Default gateway: 64.71.151.65
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/f767e1a3-0323-4cde-bd25-4ebc5f543c99">


#### 7.- On new screen _Static network configurations_, under _Host specific configurations_, select:
*Host 1*
* MAC Address: 3c:ec:ef:1f:39:40
* IP address (IPv4): 64.71.151.84

Click Add another host configuration
*Host 2*
* MAC Address: 3c:ec:ef:1d:75:3c
* IP address (IPv4): 64.71.151.85

Click Add another host configuration
*Host 3*
* MAC Address: 3c:ec:ef:1f:36:cc
* IP address (IPv4): 64.71.151.86

Click Next
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/16a6efea-2c96-428e-9b39-8ab8e9d73edc">


#### 8.- On new screen _Operators_, select:
Install OpenShift Virtualization `this is to allow the creation of virtual machines for github runners, for example`

Click Next
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/5b38044a-6156-47c3-ac88-0f84a8fdbca0">


#### 9.- On new screen _Host discovery_, click _Add hosts_, then select:
Provisioning type: Full image file - Download a self-contained ISO
SSH public key: `upload one for ssh access to node`

Click _Generate Discovery ISO_
<img width="1719" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/be944e8a-8748-4f8b-b9fd-92ac4aeb2bae">


#### 10.- On new screen _Add hosts_, copy and save the _Command to download the ISO:_. e.g.
```
wget -O discovery_image_demo.iso 'https://api.openshift.com/api/assisted-images/bytoken/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MTIzNTYzMDcsInN1YiI6ImNkODcwYmUyLTgxYzQtNDk4NC05NGI5LTA1NGYzMjk1NjJkNSJ9.WrFWXbA0nJdFXaPg8kWkTmDhDqYAy2bUDFvg-l8uP3g/4.15/x86_64/full.iso'
```

Click _Close_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/6b2002c8-5c81-4055-870a-d87fe291842c">


#### 11.- ssh into the minio samba server. Access may be needed to be granted by a current user, by adding a public key into the `~/.ssh/authorized_hosts` file
```
ssh minio@65.49.37.28 -p 4492
```
Navigate to sambashare directory
```
cd /sambashare
```
Download file
```
wget -O discovery_image_lab.iso 'https://api.openshift.com ...
```
Note the file location
```
minio@min-lxc01:/sambashare$ ls -ltr | tail -1
-rw-rw-r-- 1 minio        minio  1169162240 abr  5 10:30 discovery_image_lab.iso
```


#### 12.- For each host, navigate to its BMC server. Login using BMC credentials. See an engineering staff member for 1Password credentials
<img width="456" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/9253ef30-c5f8-41f6-a293-2284df1e9670">
Once in, navigate to `Virtual Media` > `CD-ROM image`
Change the _Path to Image_ to that of the ISO downloaded to the /sambashare directory
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/451d69f3-dc6f-4f6a-a95c-87581514b0d2">
Click Mount, Save, Unmount, Save, Mount, Save, Unmount, Save - confirming each time


#### 13.- Navigate to _Remote Control_ > _Remote Console_, then _Launch Console_. Open the Keyboard. Select in the upper menu, _Power Control_ > _Set Power Reset_
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/524f8f04-00c0-4dbf-975b-c5a840045fb4">
**Be attentive!** Click F11 continuously when the screen prompts for it. This is to change to boot device temporarily. 
Select the CDROM option. Wait for the system to fully boot. The close the Console window and return the the Red Hat Openshift Installation.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/32a05460-2742-436f-bee4-62c45338f80e">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ba2ea6d6-a0ce-4524-928d-ed898d31db42">


#### 14.- Back on the _Install OpenShift with the Assisted Installer_ > _Host discovery_ page, wait for the nodes to be discovered.
Click the ellipsis at the end of the table and select _Change hostname`
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/f2cbd201-78f2-4217-8b57-b411557a855a">
Change
New hostname: `use last number in the host ip address e.g. 25, 26 and 27`
Click _Change_
Under _Role_, select _Control plane node_ from the dropdown
<img width="1727" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/6ef6dc02-0b63-453c-82ce-de1ec1320d96">
Click Next
<img width="1723" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/0de3f0d1-f197-4486-b854-8bcec4ec3355">
Click Next again


#### 15.- On new page _Install OpenShift with the Assisted Installer_, _Networking_
Add an API IP, to reach resources: 64.71.151.82
Add an Ingress IP, 64.71.151.83
<img width="1711" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/17240edd-e533-46b8-ad61-ec8b21c46385">
Ensure all Host Inventory is _Ready_
<img width="1704" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/dce4b25d-68e5-44f2-90e8-445197200fc1">
Click Next


#### 16.- On new screen _Install OpenShift with the Assisted Installer_ > _Review and create_
Ensure all checks are green
<img width="1711" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2253d896-84e8-48ba-a6c9-2a86dc59d0f0">
![image](https://github.com/allanrogerr/public/assets/16472240/bc033816-793d-4bf0-a475-62281b73af50)
Click Install Cluster
<img width="1716" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ff514334-1079-4573-82b8-9613d2070996">
Wait for al least 30 minutes for cluster to be installed


