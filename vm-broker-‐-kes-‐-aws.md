Login to AWS
console.aws.amazon.com/console

Go to the AWS console and create a new user
Navigate to Identity and Access Management (IAM)
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/bc366b4a-e7c1-46cc-9df0-d4337fa56aae">

Navigate to Users > Create User > Add a name > Click next
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/22d37402-16d8-493e-b0f3-5512567d6e2a">

In the following "Set permissions" screen, click Create Policy.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/b4fd466e-28b1-4601-8061-611fe8b9bedb">

On the following screen, click JSON and paste the following to create a custom AWS policy. 
Click Next. Then click Create Policy.
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1578498399136",
      "Action": [
        "secretsmanager:CreateSecret",
        "secretsmanager:DeleteSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:ListSecrets"
      ],
      "Effect": "Allow",
      "Resource": "*"
    },
    {
      "Sid": "Stmt1578498562539",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:Encrypt"
      ],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/d2934bc9-8a17-4048-9a83-611ceffdf259">

Return to the Create User page, and Refresh Policies
<img width="234" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/86a1f949-9901-4cb4-8caa-f2b9c6d1506a">

Select the kes-policy and Click Next. Then Click Create User
<img width="1313" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/b5e6ea84-46ac-493f-9089-5d79ffb36d8f">

Navigate to IAM > Users > kes. Click Create access key
Choose Command Line Interface
<img width="1363" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/96cc6862-e576-4ce0-aa04-6aaa1ef0f5e0">

Note:
```
Access key | Secret access key
-- | --
AKIA3JZRSDVQZ4WVBJEM | +mG+oMLTQQegMQtMwFJt0eaJZDswh/H6SLvsqZcTHide
```

### On kes-server
ssh -p 20070 ubuntu@65.49.37.21 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
#### In kes config_aws.yml modify keystore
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
  aws:
    secretsmanager:
      endpoint: secretsmanager.us-east-2.amazonaws.com  # Use the SecretsManager in your region.
      region:   us-east-2                               # Use your region
      kmskey:   ""                                      # Your AWS-KMS master key (CMK) - optional.
      credentials:
        accesskey: "AKIA3JZRSDVQZ4WVBJEM" # Your AWS Access Key
        secretkey: "+mG+oMLTQQegMQtMwFJt0eaJZDswh/H6SLvsqZcTHide" # Your AWS Secret Key
      
```

#### Restart KES.
#### On minio instance `kes-minio.lab.min.dev`, create a new bucket and key
<img width="1353" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/14ec1a0a-0156-47da-b8e3-61bcd9f977bc">

#### Test encryption
<img width="312" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2d86190e-1e46-4155-ba28-4773babaecb5">

#### Note API logs are available in Azure
<img width="1526" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/4f60fe56-8ac3-4238-88c5-baca06bb685a">

