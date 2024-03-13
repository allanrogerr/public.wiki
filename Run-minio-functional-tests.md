```
cd ~
wget https://dl.min.io/server/minio/release/linux-amd64/minio
cp ~/minio ~/github/minio/
chmod +x ~/github/minio/minio

wget https://go.dev/dl/go1.21.7.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.7.linux-amd64.tar.gz
cat <<EOF >> $HOME/.profile 
export PATH=$PATH:/usr/local/go/bin:~/go/bin
EOF
cat ~/.profile 
source ~/.profile
go version
```
```
cd ~/github/minio && ./buildscripts/verify-build.sh
```