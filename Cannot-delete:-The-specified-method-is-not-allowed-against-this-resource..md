#### 1.-
```
mc rb --force acme/test
mc: <ERROR> Failed to remove `acme/test`. The specified method is not allowed against this resource.
```

#### 2.-
```
mc admin heal acme/test
```
or
```
mc admin heal -r --remove acme/test
```

#### 3.-
```
mc rm --recursive --force acme/test
```
```
Created delete marker `acme/test/156157869_9e929563d3_o.jpg` (versionId=8aef5158-dedd-489f-a4cb-9e37b773ec48).
```
```
mc rb --force acme/test
```
```
Removed `acme/test/156157869_9e929563d3_o.jpg` (versionId=8aef5158-dedd-489f-a4cb-9e37b773ec48).
```