Status: Open

# Pull Request
https://github.com/minio/operator/pull/1393


# Issues
RuntimeClassName is currently defined as a pointer to a string. It should simply be a string to simplify downstream usage in console.

# Tests

1a. Clone ```https://github.com/allanrogerr/operator.git```

1b. Checkout ```fix-runtimeclass-string```

2. Comment out "destroy_kind" from testing/deploy-tenant.sh

3. Add ```runtimeClassName: runc``` to examples/kustomization/tenant-lite/tenant.yaml
<img width="813" alt="image" src="https://user-images.githubusercontent.com/16472240/212009192-b8429a25-b809-4830-9d94-6c1a6cdaba2d.png">

4. Run ```testing/deploy-tenant.sh```

5. Define ```runc```
```
cat <<EOF | kubectl apply -f -
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: runc
handler: runc
EOF
```

6. Observe tenant pods with runc
```
k -n tenant-lite get pods
k -n tenant-lite describe pod/storage-lite-pool-0-0 | grep "Runtime Class Name"
```
<img width="870" alt="image" src="https://user-images.githubusercontent.com/16472240/212010859-583bba6c-ffa2-47c8-9289-39e0cabbc171.png">
