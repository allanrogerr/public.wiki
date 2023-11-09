Log into GCP console (https://console.cloud.google.com/). Create a new project or select an existing project.
<img width="1464" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ace92fbb-16c4-4691-9cc5-e829c1a23e5a">

Navigate to Security > Data Protection > Secret Manager. 
https://console.cloud.google.com/security/secret-manager
Enable if not already enabled.
<img width="1008" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/02b5b874-1f94-468a-9412-70ab6688a2ab">

Navigate to IAM & Admin > Service Accounts
https://console.cloud.google.com/iam-admin/serviceaccounts

Create a service account for KES
<img width="1352" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/40e77dbf-e404-4d47-978c-406d00479a27">

Assign it roles
```
 secretmanager.secrets.create
 secretmanager.secrets.delete
 secretmanager.secrets.get
 secretmanager.versions.add
 secretmanager.versions.access
```



