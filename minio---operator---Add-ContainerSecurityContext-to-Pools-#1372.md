Status: Open

# Pull Request
https://github.com/minio/operator/pull/1372

# Issues
https://github.com/minio/operator/issues/1366
https://github.com/minio/operator/issues/1310
https://github.com/minio/operator/issues/1267

# Steps

1a. Commented out "destroy_kind" from ./testing/check-helm.sh

b. Run ./testing/check-helm.sh 

c. Observe operator, console and tenant without Container Security Context
```
k get pod/minio-operator-6699f5484b-44hrk -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get pod/console-76658fcbb-2wj98 -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get tenant/minio1 -n default -o jsonpath="{.spec.pools[0].containerSecurityContext}"
```
Operator
![image](https://user-images.githubusercontent.com/16472240/210018217-06f2f81b-2401-4edf-8d35-ef0cbf114ee1.png)
Console
![image](https://user-images.githubusercontent.com/16472240/210018224-7704619d-3363-4ac4-bd23-0ecfb63edaa6.png)
Tenant
![image](https://user-images.githubusercontent.com/16472240/210018233-df35e54f-bee1-4ec6-b47d-d998032da425.png)


d. Commented out "destroy_kind" from ./testing/deploy-tenant.sh 

e. Run ./testing/deploy-tenant.sh 

f. Observe operator, console and tenant without Container Security Context
```
k get pod/minio-operator-7f7fc7c985-7gfzn -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}
k get pod/console-5c7b9cc488-qjn2c -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get tenant/storage-lite -n tenant-lite -o jsonpath="{.spec.pools[0].containerSecurityContext}"
```
Note: kustomize minio-operator values are defaulted in testing/dev/deployment.yaml
Operator
![image](https://user-images.githubusercontent.com/16472240/210018252-6473c760-8e48-4758-9ea5-6ac5dfc4883f.png)
Console
![image](https://user-images.githubusercontent.com/16472240/210018256-f45b308a-72a9-4edd-abe0-ba62d905a0a2.png)
Tenant
![image](https://user-images.githubusercontent.com/16472240/210018269-f8cc5b59-771f-43e0-acbf-d1f231013caa.png)


g. Modify temporarily
  helm/operator/values.yaml
    Add the following yaml snippet under "console" and "operator"
  helm/tenant/values.yaml
    Add the following yaml snippet under "pools"

```
containerSecurityContext:
  runAsUser: 1000
  runAsGroup: 1000
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: false
  capabilities:
    add:
      - ALL
    drop:
      - ALL
```

Modify temporarily
 examples/kustomization/tenant-lite/tenant.yaml
    Add the following yaml snippet under "pools"

```
containerSecurityContext:
  runAsUser: 1000
  runAsGroup: 1000
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: false
  capabilities:
    add:
      - ALL
    drop:
      - ALL
```

Modify temporarily
```
  resources/base/console-ui.yaml
  resources/base/deployment.yaml
    Add the following yaml snippet under "containers"
```

```
securityContext:
  runAsUser: 1000
  runAsGroup: 1000
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: false
  capabilities:
    add:
      - ALL
    drop:
      - ALL
```

h. Run ./testing/check-helm.sh again

i. After the test completes, observe operator, console and tenant output yamls with the above Container Security Context
e.g.
```
k get pod/minio-operator-8bbdb59d6-m8qh9 -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get pod/console-857cc4f4fb-zn5fv -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get tenant/minio1 -n default -o jsonpath="{.spec.pools[0].containerSecurityContext}"
```
Operator
![image](https://user-images.githubusercontent.com/16472240/210018284-caefc033-49e8-4974-898a-9bd499f9af96.png)
Console
![image](https://user-images.githubusercontent.com/16472240/210018289-4747e781-2e16-4f22-ba46-be047ee105de.png)
Tenant
![image](https://user-images.githubusercontent.com/16472240/210018299-118e2a09-fb5e-46a2-9661-d1265c949c2f.png)


j. Run ./testing/deploy-tenant.sh again

k. After the test completes, observe operator, console and tenant output yamls with the above Container Security Contexts
  e.g.
```
k get pod/minio-operator-95c4dc86-gqnvd -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get pod/console-988f7d86d-nnr6g -n minio-operator -o jsonpath="{.spec.containers[0].securityContext}"
k get tenant/storage-lite -n tenant-lite -o jsonpath="{.spec.pools[0].containerSecurityContext}"
```
Operator
![image](https://user-images.githubusercontent.com/16472240/210018307-6986c643-f653-42e7-b9c7-afa5cebebd91.png)
Console
![image](https://user-images.githubusercontent.com/16472240/210018318-ddbf99cf-fe79-4adc-a33b-fc9e1ad801c1.png)
Tenant
![image](https://user-images.githubusercontent.com/16472240/210018327-773aaa92-edca-4bbf-9f47-4bd17810e204.png)


