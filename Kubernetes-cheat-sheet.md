### Helmwave installation
For OS Windows, you need to use WSL (Windows Subsystem for Linux) to run helmwave. Follow these steps:
```shell
wget -c https://github.com/helmwave/helmwave/releases/download/v0.42.2/helmwave_0.42.2_linux_amd64.tar.gz -O - | tar -xz
mv helmwave /usr/local/bin/
```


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
```
kubectl patch pvc pvc_name -p '{"metadata":{"finalizers":null}}'
```

### Other links
```
https://stackoverflow.com/questions/51646957/helm-could-not-find-tiller (Could not find tiller fix)
```
