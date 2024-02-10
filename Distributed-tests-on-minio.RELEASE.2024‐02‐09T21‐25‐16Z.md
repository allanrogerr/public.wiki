### Distributed tests on minio.RELEASE.2024-02-09T21-25-16Z

#### 0.- Setup
```
mkdir -p ~/mc && cd ~/mc && rm -rf mc* && wget http://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc && cd ~

~/mc/mc alias set acme https://acme-0-0.lab.min.dev:9000 minioadmin minioadmin 
~/mc/mc admin info acme
```
```
Added `acme` successfully.
●  acme-0-0.lab.min.dev:9000
   Uptime: 21 minutes 
   Version: 2024-01-31T20:20:33Z
   Network: 4/4 OK 
   Drives: 1/1 OK 
   Pool: 1

●  acme-0-1.lab.min.dev:9000
   Uptime: 21 minutes 
   Version: 2024-01-31T20:20:33Z
   Network: 4/4 OK 
   Drives: 1/1 OK 
   Pool: 1

●  acme-0-2.lab.min.dev:9000
   Uptime: 21 minutes 
   Version: 2024-01-31T20:20:33Z
   Network: 4/4 OK 
   Drives: 1/1 OK 
   Pool: 1

●  acme-0-3.lab.min.dev:9000
   Uptime: 21 minutes 
   Version: 2024-01-31T20:20:33Z
   Network: 4/4 OK 
   Drives: 1/1 OK 
   Pool: 1

Pools:
   1st, Erasure sets: 1, Drives per erasure set: 4

4 drives online, 0 drives offline
```

#### 1.- Register
```
~/mc/mc license register acme --name acme-distributed-minio.RELEASE.2024-02-09T21-25-16Z --license ~/licence.txt
```
```
acme registered successfully.
```

#### 2.- Trace
```
~/mc/mc admin trace -a acme > out.log 2>&1 &
tail -f out.log
```

#### 3.- Support Perf (new terminal)
```
~/mc/mc support perf acme
```
```
NetPerf: ✔ 

NODE                             	RX   	TX       	                                           
https://acme-0-0.lab.min.dev:9000	0 B/s	337 MiB/s	Err: network disconnection issues detected	
https://acme-0-1.lab.min.dev:9000	0 B/s	0 B/s    	Err: network disconnection issues detected	
https://acme-0-2.lab.min.dev:9000	0 B/s	241 MiB/s	Err: network disconnection issues detected	
https://acme-0-3.lab.min.dev:9000	0 B/s	477 MiB/s	Err: network disconnection issues detected	

DrivePerf: ✔ 

NODE                             	PATH     	READ	WRITE	                                              
https://acme-0-3.lab.min.dev:9000	/tmp/data	✗   	✗    	Err: Expected read 1073741824, read 368705536	
https://acme-0-2.lab.min.dev:9000	/tmp/data	✗   	✗    	Err: Expected read 1073741824, read 395051008	
https://acme-0-1.lab.min.dev:9000	/tmp/data	✗   	✗    	Err: Expected read 1073741824, read 381681664	
https://acme-0-0.lab.min.dev:9000	/tmp/data	✗   	✗    	Err: Expected read 1073741824, read 385613824	

ObjectPerf: ✗  (Err: not enough usable space available to perform speedtest - expected 2.0 GiB, got 0 B)

Client: ✔ 

ENDPOINT                         	TX       	 
https://acme-0-0.lab.min.dev:9000	306 MiB/s		
mc: Uploaded performance report to SUBNET successfully
```

#### 4.- Support Locks
```
~/mc/mc support top locks acme
```
```
Since                 Type    Owner                 Resource                                                                                                                                              
29 minutes ago        WRITE   acme-0-1.lab.min....  .minio.sys/leader.lock  
```

#### 5.- Support Profile 
```
~/mc/mc support profile acme
```
```
mc: Profiling 'acme' for 10 seconds... 
mc: Profiling data uploaded to SUBNET successfully
```

Grafana
<img width="1727" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/645dfb25-2e67-4635-a74f-7c25d40a3a5c">
