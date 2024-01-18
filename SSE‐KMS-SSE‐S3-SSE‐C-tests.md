https://min.io/docs/minio/macos/administration/server-side-encryption.html
```
SSE-KMS
mc/mc mb minio-client/sse-kms --insecure
mc/mc encrypt set sse-kms minio-key minio-client/sse-kms --insecure

mc/mc cp \
/home/ubuntu/public.crt minio-client/sse-kms/public.crt \
--insecure

mc/mc stat minio-client/sse-kms/public.crt \
--insecure
Name      : public.crt
Date      : 2024-01-18 17:34:47 UTC 
Size      : 485 B  
ETag      : a70238a54f2d29c5e78ce43c2ad1e81d 
Type      : file 
Encryption: SSE-KMS (arn:aws:kms:minio-key)
Metadata  :
  Content-Type: application/x-x509-ca-cert 


SSE-S3
mc/mc mb minio-client/sse-s3 --insecure
mc/mc encrypt set sse-s3 minio-client/sse-s3 --insecure

mc/mc cp \
/home/ubuntu/public.crt minio-client/sse-s3/public.crt \
--insecure

mc/mc stat minio-client/sse-s3/public.crt \
--insecure
Name      : public.crt
Date      : 2024-01-18 17:36:13 UTC 
Size      : 485 B  
ETag      : 4c12f4db18f058585d9a849bd44e4e45 
Type      : file 
Encryption: SSE-S3
Metadata  :
  Content-Type: application/x-x509-ca-cert 


SSE-C
mc/mc mb minio-client/test --insecure
mc/mc cp \
/home/ubuntu/public.crt minio-client/test/public.crt \
--encrypt-key "minio-client/test/=c2VjcmV0ZW5jcnlwdGlvbmtleWNoYW5nZW1lMTIzNAo=" \
--insecure

mc/mc stat minio-client/test/public.crt --insecure
mc: <ERROR> Unable to stat `minio-client/test/public.crt`. The object was stored using a form of Server Side Encryption. The correct parameters must be provided to retrieve the object.

mc/mc stat minio-client/test/public.crt \
--encrypt-key "minio-client/test/=c2VjcmV0ZW5jcnlwdGlvbmtleWNoYW5nZW1lMTIzNAx=" \
--insecure
mc: <ERROR> Unable to stat `minio-client/test/public.crt`. Insufficient permissions to access this path `https://kes-client.lab.min.dev:9000/test/public.crt`.

mc/mc stat minio-client/test/public.crt \
--encrypt-key "minio-client/test/=c2VjcmV0ZW5jcnlwdGlvbmtleWNoYW5nZW1lMTIzNAox=" \
--insecure
mc: <ERROR> Unable to parse encryption keys. Encryption key should be 32 bytes plain text key or 44 bytes base64 encoded key.

mc/mc stat minio-client/test/public.crt \
--encrypt-key "minio-client/test/=c2VjcmV0ZW5jcnlwdGlvbmtleWNoYW5nZW1lMTIzNAo=" \
--insecure
Name      : public.crt
Date      : 2024-01-18 17:14:48 UTC 
Size      : 485 B  
ETag      : c55251502d78d9eaca47a99c3b4108d0 
Type      : file 
Encryption: SSE-C
Metadata  :
  Content-Type: application/x-x509-ca-cert 
```