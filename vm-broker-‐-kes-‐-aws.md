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
Choose "Other" use case
<img width="1363" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/96cc6862-e576-4ce0-aa04-6aaa1ef0f5e0">

Note:
```
Access key | Secret access key
AKIA3JZRSDVQRG57MTKY | rEsFFWO1MtGgGjcddSrsAdQOucuprlXlG1by+lC7
-- | --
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
      endpoint: secretsmanager.us-east-1.amazonaws.com  # Use the SecretsManager in your region.
      region:   us-east-1                               # Use your region
      credentials:
        accesskey: "AKIA3JZRSDVQRG57MTKY" # Your AWS Access Key
        secretkey: "rEsFFWO1MtGgGjcddSrsAdQOucuprlXlG1by+lC7" # Your AWS Secret Key
      
```

#### Restart KES.
#### On minio instance `kes-minio.lab.min.dev`, create a new bucket and key
<img width="1285" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/334b2b2f-4fea-4f6c-8a77-390e2f9a8a84">

#### Test encryption
<img width="281" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2e9dff2d-54f8-4c92-a207-78807cf64d50">

#### Note API logs are available in AWS using Cloud Trail
https://us-east-2.console.aws.amazon.com/cloudtrail
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/db4e7042-115d-400a-b540-a7bc98d9847f">
