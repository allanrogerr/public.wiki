#### Install basic packages
```
sudo apt update && sudo apt upgrade -y && sudo apt install curl wget vim dnsutils git iproute2 build-essential -y
```

#### Install go
```
wget https://go.dev/dl/go1.21.9.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.9.linux-amd64.tar.gz
cat <<EOF >> $HOME/.profile 
export PATH=$PATH:/usr/local/go/bin:~/go/bin
EOF
cat $HOME/.profile 
source $HOME/.profile
go version
```

#### Get docker 
```
#https://docs.docker.com/engine/install/ubuntu/

# Uninstall all conflicting packages
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done

# Install using the apt repository
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update -y

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

sudo docker run hello-world
docker run hello-world

# Manage Docker as a non-root user
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

docker run hello-world
```

#### Run ClamAV
```
docker run --name clamav -d -p 3310:3310 clamav/clamav:latest
```

#### Build scanner
```
cd ~ && mkdir -p github && cd github
git clone https://github.com/r-scheele/scanner.git
cd scanner && git checkout main

docker run -d -p 5000:5000 --restart always --name registry registry:2
docker build -t localhost:5000/scanner:latest .
docker push localhost:5000/scanner:latest
docker run -d -p 8080:8080 -e CLAMD_HOST=clamav --link=clamav --name scanner localhost:5000/scanner:latest
```


#### Tests
##### 0
```
curl -i http://localhost:8080/
```
```
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Origin
Date: Thu, 02 May 2024 22:31:17 GMT
Content-Length: 5

"OK"
```

##### 1
```
docker stop clamav
curl -i http://localhost:8080/
```
```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Vary: Origin
Date: Thu, 02 May 2024 22:32:31 GMT
Content-Length: 35

{"message":"Could not ping clamd"}
```

##### 2
```
curl -i -F "name=README.md" -F "file=@./README.md" http://localhost:8080/scan
```
```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Vary: Origin
Date: Thu, 02 May 2024 22:33:15 GMT
Content-Length: 131

{"Raw":"Could not scan chunk","Description":"dial tcp 172.17.0.2:3310: i/o timeout","Path":"","Hash":"","Size":0,"Status":"ERROR"}
```

##### 3
```
docker start clamav
curl -i -F "name=README.md" -F "file=@./README.md" http://localhost:8080/scan
```
```
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Origin
Date: Thu, 02 May 2024 22:34:14 GMT
Content-Length: 87

{"Raw":"stream: OK","Description":"","Path":"stream","Hash":"","Size":0,"Status":"OK"}
```

##### 4
```
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > clamav-eicar
curl -i -F "name=clamav-eicar" -F "file=@./clamav-eicar" http://localhost:8080/scan
``` 
```
HTTP/1.1 451 Unavailable For Legal Reasons
Content-Type: application/json
Vary: Origin
Date: Thu, 02 May 2024 22:37:23 GMT
Content-Length: 124

{"Raw":"stream: Eicar-Signature FOUND","Description":"Eicar-Signature","Path":"stream","Hash":"","Size":0,"Status":"FOUND"}
```