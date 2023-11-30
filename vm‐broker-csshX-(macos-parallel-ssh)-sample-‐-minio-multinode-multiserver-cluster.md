#### Install cssX 
See https://formulae.brew.sh/formula/csshx
```
brew install csshx
```


#### Tweak the install
See https://stackoverflow.com/questions/64837097/cant-make-csshx-working-on-mac-os-big-sur/70283732#70283732
```
vi /opt/homebrew/bin/csshX
```
Change line
```
use POSIX   qw(tmpnam);
```
to 
```
#use POSIX   qw(tmpnam);
use File::Temp   qw(tmpnam);
```

Change line
```
#!/usr/bin/perl
```
to
```
#!/usr/bin/perl5.30
```


#### Create child instances
Using vm-broker spinup multiple instances on the same node. Add your public key to them at the same time of creation.
![image](https://github.com/allanrogerr/public/assets/16472240/084492d0-71c0-4ab1-a227-49e64560fda4)
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/f19a5ef5-f4d4-4283-add7-13b2c8461c49">


#### Copy
Copy script to instances: https://github.com/allanrogerr/public/blob/main/minio/supporting-scripts/multi-node.sh
```
chmod +x multi-node.sh
scp -P 20090 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off" multi-node.sh ubuntu@65.49.37.23:/home/ubuntu/multi-node.sh
scp -P 20037 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off" multi-node.sh ubuntu@65.49.37.23:/home/ubuntu/multi-node.sh
scp -P 20015 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off" multi-node.sh ubuntu@65.49.37.23:/home/ubuntu/multi-node.sh
scp -P 20064 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off" multi-node.sh ubuntu@65.49.37.23:/home/ubuntu/multi-node.sh
```


#### Create a csshX command. 
Similar to the following, using the instances' details
```
csshX \
ubuntu@65.49.37.23:20090 \
ubuntu@65.49.37.23:20037 \
ubuntu@65.49.37.23:20015 \
ubuntu@65.49.37.23:20064
```
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/21ff0b98-55a3-40ff-b1cc-06866fefbca5">

#### Run from the macos terminal
```
./multi-node.sh https minio-demo lab.min.dev minio-demo4.lab.min.dev,minio-demo5.lab.min.dev,minio-demo6.lab.min.dev,minio-demo7.lab.min.dev 4 4
```
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/114cdbe7-c741-4600-9aa7-7e66117de6a6">


#### Access the cluster at https://minio-demo4.lab.min.dev:9090/browser