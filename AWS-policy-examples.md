User can list memes/outgoing but it cannot list memes/incoming
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowBucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::memes"
            ]
        },
        {
            "Sid": "AllowUploadToIncoming",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::memes/incoming/*"
            ]
        },
        {
            "Sid": "AllowListingOutgoing",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::memes"
            ],
            "Condition": {
                "StringLike": {
                    "s3:prefix": [
                        "outgoing",
                        "outgoing/*"
                    ]
                }
            }
        },
        {
            "Sid": "AllowDownloadFromOutgoing",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::memes/outgoing/*"
            ]
        },
        {
            "Sid": "DenyUploadToOutgoing",
            "Effect": "Deny",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::memes/outgoing/*"
            ]
        },
        {
            "Sid": "DenyListingIncoming",
            "Effect": "Deny",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::memes"
            ],
            "Condition": {
                "StringLike": {
                    "s3:prefix": [
                        "incoming",
                        "incoming/*"
                    ]
                }
            }
        }
    ]
}
```