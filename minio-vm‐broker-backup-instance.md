### Login
![image](https://github.com/allanrogerr/public/assets/16472240/7a84c3db-9f4c-4cd5-892c-0c3e9b29bf5a)

***

### Navigate to Instances
![image](https://github.com/allanrogerr/public/assets/16472240/a107ec8a-84f5-4158-ba1d-c852f4af03e1)

***

### Search for an instance
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/ebec32e1-5dd2-4348-b3ae-f5fbd37ba5a7">

***

### Optional:
ssh into the instance and make a change. e.g.
```
ssh -p 30055 ubuntu@65.49.37.20
cat > test.out << EOF
> Hello World!
> EOF
```
<img width="549" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/28bf0ab7-fca9-4ec1-afb5-6f83d8398eaf">

***

### Navigate to Instances > Backups
There may be a few backups already available, as show in the screenshot.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/6f9194e5-9e40-4bf9-bc65-d0a5cf04c03f">

***

### Click Create Backup +.
Observe the legend.
![image](https://github.com/allanrogerr/public/assets/16472240/d2a5cbb1-f6ba-4172-a653-34077f54f4ef)

***

### Navigate to Instances > Audit
Click the refresh icon to periodically monitor the creation of the backup.
Observe when the audit mentions for example, _opType: backup, name: backup_2023-08-08-10-3807, state: success..._
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/2ec62e71-34fd-47a6-97cb-eb07620eb939">

***

### Once the backup is complete, navigate to Backups
Observe a summary of the backups available. Add or remove columns with the column selector.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/1ff23a18-4ac1-4aba-919f-ae0d1fa561d3">

***

### Click the record to navigate to the Summary page.
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/267810bf-5e47-4f85-a10f-231f681a5a86">

***

Follow with https://github.com/allanrogerr/public/wiki/minio-vm%E2%80%90broker-restore-instance
