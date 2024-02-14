#### Populate test data
```
mc rb --force source/versioned
mc mb source/versioned
mc rb --force target/versioned
mc mb target/versioned
mc version enable source/versioned
mc version enable target/versioned
mc cp --recursive ~/uuid source/versioned
```

#### Start mirror and trace; Observe stall. No activity on trace
```
mc mirror --watch --json source/versioned target/versioned
mc admin trace source
```
<img width="1335" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/aa2e7525-4127-4dd3-b77a-5f7df1f8dfb8">
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/eaedba3d-d5ac-466d-9dc4-78e0f0e88660">


#### Cause network packet loss
```
for i in {1..5}; do echo $(( ( 10*$i ) )); sudo lxc exec mc-mirror-source -- sudo tc qdisc add dev eth0 root netem loss $(( ( 10*$i ) + 50 ))%; sleep $(( $i )); done
for i in {1..10}; do echo $(( 100 - ($i * 10) )); sudo lxc exec mc-mirror-source -- sudo tc qdisc add dev eth0 root netem loss $(( 100 - ($i * 10) ))%; sleep $(( $i )); done
sudo lxc exec mc-mirror-source -- sudo tc qdisc del dev eth0 root
```

#### Validate data
```
mc ls --recursive --summarize source/versioned | grep "Total"
mc ls --recursive --summarize target/versioned | grep "Total"
```
```
Total Size: 895 MiB
Total Objects: 896
Total Size: 0 B
Total Objects: 0
```
<img width="806" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/e417036a-1560-404e-8d09-2ce9f04ed4f4">
