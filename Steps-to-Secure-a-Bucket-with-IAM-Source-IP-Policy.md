Based on the https://docs.min.io/enterprise/aistor-object-store/administration/iam/access/ and the codebase analysis:                                                                       
                                                                                                                                                                                            
Step 1: Create the bucket and upload objects                                                              
```
./mc mb local/secure-bucket
echo "hello world" | ./mc pipe local/secure-bucket/testfile.txt
```

Step 2: Write the IAM policy JSON

Save this as ip-policy.json. This uses the recommended Allow + Deny with NotIpAddress pattern (Deny always overrides Allow in IAM evaluation):
```
cat > /tmp/ip-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::secure-bucket",
        "arn:aws:s3:::secure-bucket/*"
      ]
    },
    {
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::secure-bucket",
        "arn:aws:s3:::secure-bucket/*"
      ],
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": "127.0.0.1/32"
        }
      }
    }
  ]
}
EOF
```
This means: Allow the listed actions on secure-bucket, but Deny everything if the source IP is not 127.0.0.1.

Step 3: Create the policy on the server
```
./mc admin policy create local ip-restricted /tmp/ip-policy.json
```

Step 4: Create a dedicated IAM user
```
./mc admin user add local ipuser ipuser-secret-password
```

Step 5: Attach the policy to the user
```
./mc admin policy attach local ip-restricted --user=ipuser
```

Step 6: Verify
```
./mc alias set ipuser_alias http://127.0.0.1:30081 ipuser ipuser-secret-password
ec alias set ipuser_alias <remote host exposing port 30081> ipuser ipuser-secret-password
./mc admin user info ipuser_alias ipuser
ec admin user info ipuser_alias ipuser
```

Step 7: Test access
From 127.0.0.1 (should succeed):
```
./mc ls ipuser_alias/secure-bucket/testfile.txt
```

From other IP (should get 403 Access Denied):
```
ec ls ipuser_alias/secure-bucket/testfile.txt
```

Spoofing Warning

The codebase confirms MinIO trusts X-Forwarded-For unconditionally when _MINIO_API_XFF_HEADER=on (the default). For real security:
- Ensure clients cannot reach MinIO directly (only through the LB)
- Ensure nginx overwrites (not appends to) the X-Forwarded-For header from the true client IP