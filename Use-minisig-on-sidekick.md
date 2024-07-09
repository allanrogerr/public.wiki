```
wget https://github.com/minio/sidekick/releases/latest/download/sidekick-linux-amd64
wget https://github.com/jedisct1/minisign/releases/download/0.11/minisign-0.11-linux.tar.gz
tar -xvf minisign-0.11-linux.tar.gz
wget https://github.com/minio/sidekick/releases/download/v7.0.0/sidekick-linux-amd64.minisig
minisign-linux/x86_64/minisign -Vm sidekick-linux-amd64 -P RWTx5Zr1tiHQLwG9keckT0c45M3AGeHD6IvimQHpyRywVWGbP1aVSGav
```
```
Signature and comment signature verified
Trusted comment: timestamp:1719601375 filename:sidekick
```