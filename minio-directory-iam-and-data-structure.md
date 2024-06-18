```
➜ tree -a /mnt/data
/mnt/data
├── minio1
│   └── .minio.sys
│       ├── buckets
│       │   ├── .bloomcycle.bin
│       │   │   └── xl.meta
│       │   └── .usage.json
│       │       └── xl.meta
│       ├── config
│       │   ├── config.json
│       │   │   └── xl.meta
│       │   └── iam
│       │       ├── format.json
│       │       │   └── xl.meta
│       │       ├── groups
│       │       │   └── browsers
│       │       │       └── members.json
│       │       │           └── xl.meta
│       │       ├── policies
│       │       │   └── lister
│       │       │       └── policy.json
│       │       │           └── xl.meta
│       │       ├── policydb
│       │       │   └── groups
│       │       │       └── browsers.json
│       │       │           └── xl.meta
│       │       └── users
│       │           └── newuser
│       │               └── identity.json
│       │                   └── xl.meta
│       ├── format.json
│       ├── multipart
│       ├── pool.bin
│       │   └── xl.meta
│       └── tmp
│           ├── 2710f319-5a10-462c-b122-398c31b8e483
│           └── .trash
│               ├── d0988e4f-d908-4c52-9b5f-b904f095ab54
│               │   └── xl.meta.bkp
│               └── e6cfbc5f-7a1f-4336-a638-68d561bc6a06
│                   └── xl.meta.bkp
```
```
cat /mnt/data/minio1/.minio.sys/config/iam/policies/lister/policy.json/xl.meta 
```
```
XL2 �p�&�����Ph���~:��B��Type�V2Obj��ID��DDir��l���`F��̣�����EcAlgo�EcM�EcN�EcBSize��EcIndex�EcDist��CSumAlgo�PartNums��PartETags��PartSizes����PartASizes����Size���MTime���Ph��MetaSys��x-minio-internal-inline-data�true�MetaUsr��etag� 069ad6bd34f2ff79b4e1f96cbf86da0b�content-type�application/json�v�fkx��D����null����Uwվ\F����� t�<�L6�M�j��sJ�{"Version":1,"Policy":{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["s3:ListAllMyBuckets","s3:ListBucket","s3:List*"],"Resource":["arn:aws:s3:::*"]}]},"CreateDate":"2024-06-18T14:33:07.352Z","UpdateDate":"2024-06-18T14:33:07.352Z"}%
```