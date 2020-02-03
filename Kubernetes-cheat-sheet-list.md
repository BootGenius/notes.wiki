### Minikube proxy
`kubectl proxy --address='0.0.0.0' --accept-hosts='^*$' (runs proxy)`


### Minikube
```
DefaultMemory = 2048
DefaultCPUS = 2
DefaultDiskSize = "20g"
MinimumDiskSizeMB = 2000
DefaultVMDriver = "virtualbox"
```

### Set memory and disk size (Minikube)
```
minikube config set memory 1024
minikube config set disk-size 2000MB
```

### AWS EKS
`kubectl patch pv pvc-3227b1e6-0d26-11ea-a697-02dcb6f72c1e -p "{\"metadata\":{\"finalizers\":null}}" (Patch hanging volumes)`

### Other links
```
https://stackoverflow.com/questions/51646957/helm-could-not-find-tiller (Could not find tiller fix)
```
