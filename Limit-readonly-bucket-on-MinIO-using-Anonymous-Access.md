#### Using mc, run commands on `https://play.min.io/`
```
mc rb --force play/11215
mc mb play/11215
mc anonymous set download play/11215
echo "test read only 11215" | mc pipe play/11215/test.out
```

#### Setup users and policy. Grant all privileges to test-rwpolicy-user on all buckets
```
cat << EOF > rwpolicy.json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*"
            ],
            "Resource": [
                "arn:aws:s3:::*"
            ]
        }
    ]
}
EOF
```
```
mc admin user add play test-rwpolicy-user source123
mc admin policy detach play rwpolicy --user test-rwpolicy-user
mc admin policy rm play rwpolicy
mc admin policy create play rwpolicy rwpolicy.json
mc admin policy info play rwpolicy
mc admin policy attach play rwpolicy --user test-rwpolicy-user
mc admin policy entities play --user test-rwpolicy-user
```

#### Login to https://play.min.io:9443/login as test-rwpolicy-user
#### Observe user cannot upload to bucket play/11215, but can download from it.