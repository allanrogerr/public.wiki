## This walkthru shows how to configure SSL/TLS for vm-broker instances, with examples.
 
### *.*/SSL/passThru

For *.lab.min.dev: In UI set `SSL Required` and `Enable TLS` only
For *.minio.training: In UI set `Enable TLS` only

SSH to instance

Install nginx
```
sudo apt update
sudo apt install nginx
```

Run
```
sudo openssl req -x509 -newkey rsa:4096 -nodes -sha256 -keyout /etc/ssl/private/ssl-cert-snakeoil.key -out /etc/ssl/certs/ssl-cert-snakeoil.pem -days 3650 -subj "/CN="
```

Append to `/etc/nginx/sites-available/default`
```
sudo vi /etc/nginx/sites-available/default
```
```
server {
        # SSL configuration
        #
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        include snippets/snakeoil.conf;

        root /var/www/html;
        index ssl.index.nginx-debian.htm;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }
}
```

Run
```
sudo sed 's/Welcome to nginx/Welcome to nginx\(ssl\)/' /var/www/html/index.nginx-debian.html | sudo tee /var/www/html/ssl.index.nginx-debian.htm
```

Reload nginx
```
sudo nginx -s reload
```

Curl and observe routing to correct page e.g.
```
curl https://cert-test.lab.min.dev:443 -v
curl https://cert-test-minio-training.minio.training:443 -v
```


***


### *.lab.min.dev/SSL/useOfficial

For *.lab.min.dev: In UI set `SSL Required` only

Curl and observe routing to correct page
```
curl https://cert-test.lab.min.dev:443 -v
```

<img width="1099" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/636589f3-ce9f-4b8a-ab56-e566e5e4e2d8">


***


### *.minio.training/SSL/plainHTTP

For *.minio.training: In UI set nothing

Curl and observe routing to correct page
```
curl http://cert-test-minio-training.minio.training:80 -v
```



***
