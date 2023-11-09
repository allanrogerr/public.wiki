Log into GCP console (https://console.cloud.google.com/). Create a new project or select an existing project.
<img width="1464" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ace92fbb-16c4-4691-9cc5-e829c1a23e5a">

Navigate to Security > Data Protection > Secret Manager. 
https://console.cloud.google.com/security/secret-manager
Enable if not already enabled.
<img width="1008" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/02b5b874-1f94-468a-9412-70ab6688a2ab">

Navigate to IAM & Admin > Service Accounts
https://console.cloud.google.com/iam-admin/serviceaccounts

Create a service account for KES. Click Create and Continue then Done
<img width="1352" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/40e77dbf-e404-4d47-978c-406d00479a27">

Create a new role for KES - KES Minio Client Role
Navigate to IAM & Admin > Roles. Create Role. Use "General Availability"
Add the following permissions. Click Create
```
 secretmanager.secrets.create
 secretmanager.secrets.delete
 secretmanager.secrets.get
 secretmanager.versions.add
 secretmanager.versions.access
```
<img width="957" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/6c2295a0-dd07-409f-bf29-e5b85c4775f6">

Navigate to IAM > Grant Access
Add the kes* principal and assign its role
<img width="1423" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/d0fc1e96-185c-44ac-908d-0a64128dafe3">




