Using vm-broker, create 4 instances:

Login
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/713a1943-aae5-483f-8f58-4ddf52adf5a2">

Create instances on different nodes. This is important since MinIO cannot create a cluster with minio processes running on the same IP address. Since the Google Cloud DNS resolves each minio host to specific node public IP addresses, then this limits the number of minio processes running in a cluster to the number of available nodes.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/65ca81e0-b9ec-49dd-b98f-1086f6a1927f">


