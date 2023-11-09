### On kes-server
ssh -p 20070 ubuntu@65.49.37.21 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
#### In kes config_fs.yml modify keystore
```
address: 0.0.0.0:9073 # Listen on all network interfaces on port 9073

admin:
  identity: disabled
   
tls:
  key: private.key    # The KES server TLS private key
  cert: public.crt    # The KES server TLS certificate
   
policy:
  minio: 
    allow:
    - /v1/key/create/minio-key*
    - /v1/key/generate/minio-key*
    - /v1/key/decrypt/minio-key*
    - /v1/key/list/*
    - /v1/key/delete/*
    identities:
    - 83dbfcdba05cb3256eae72f5217ac4cbc6cf866f7a80927c1981901af6d9882c # Use the identity of your client.crt
   
keystore:
  fs:
    path: /tmp/keys # Choose a directory for the secret keys
      
```

#### Restart KES.
```
kes server --config config_fs.yml
```

#### On minio instance `kes-minio.lab.min.dev`, create a new bucket and key
<img width="1273" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/baa77029-9a95-4904-ac1b-2925d067108f">

#### Test encryption
<img width="287" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/cd332e55-e988-4bdf-b91c-ddd08bf804a3">

