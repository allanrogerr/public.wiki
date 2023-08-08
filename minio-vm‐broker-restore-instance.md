Follow from https://github.com/allanrogerr/public/wiki/minio-vm%E2%80%90broker-backup-instance

### Login
![image](https://github.com/allanrogerr/public/assets/16472240/a298fd9a-d6d0-4d83-870c-cd6b7c1e23ab)

***

### Search for, and delete the previously backed up instance
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/dfecd7f9-a6bf-479a-b748-9a2bebaef048">

***

### Navigate to Backups
Select the summary of the instance to be restored
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/9acf468f-82a6-4910-99b6-7cc8c265308b">

***

### Choose a backup and click the Restore action
In this case an old backup, before any change was made, was chosen
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/3caa1970-27e8-47a2-af59-65a8d30a86d3">

***

### Navigate to Backups > Audit to monitor the restore progress, until "_state: success_" is observed
<img width="1719" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/3c097f1f-d08c-4ade-93f5-f2a571d8efbe">

***

### Navigate to Instances and ssh into the restored instance.
Note: Access to the instance may be required and may be added using Instances > Access
Observe that the previously made change is absent (see https://github.com/allanrogerr/public/wiki/minio-vm%E2%80%90broker-backup-instance)
```
ssh -p 30055 ubuntu@65.49.37.20
cat test.out
cat: test.out: No such file or directory
```
<img width="551" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ef3c828f-6a3d-4d56-bed3-32dfb53344de">

***

### Navigate to Instances and delete the instance
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/32114195-7696-4256-bd13-177c5bc754e7">

***

### Restore the latest backup
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/a940b294-3396-45c8-a3f1-f4d380f208fe">

***

### Navigate to Instances and ssh into the restored instance.
Observe that the previously made change is present (see https://github.com/allanrogerr/public/wiki/minio-vm%E2%80%90broker-backup-instance)
```
ssh -p 30055 ubuntu@65.49.37.20
cat test.out
Hello World!
```
<img width="554" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/e642fe8f-f35e-4f65-b33d-0f98e87f2616">

