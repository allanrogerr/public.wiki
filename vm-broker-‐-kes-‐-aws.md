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



