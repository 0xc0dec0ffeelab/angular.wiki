 minikube start -p k8s-vbox --driver=virtualbox --no-vtx-check --cpus=2 --memory=4096
 
 minikube stop -p k8s-vbox \
 minikube start -p k8s-vbox --no-vtx-check
 
 minikube delete -p k8s-vbox


```
+----------------------------------------------------------------------------------+
|                                Windows 主機                                      |
|----------------------------------------------------------------------------------|
|                                                                                  |
|  PowerShell / CMD                                                                |
|     ├─ minikube CLI                                                              |
|     └─ kubectl                                                                    |
|                                                                                  |
|  Windows Hypervisor / VBS / WHP                                                  |
|     └─ 提供底層虛擬化能力                                                         |
|                                                                                  |
|  VirtualBox 7.0.8                                                                |
|     └─ 啟動一台 Minikube VM : k8s-vbox                                           |
|                                                                                  |
+----------------------------------------------------------------------------------+
                                       |
                                       v
+----------------------------------------------------------------------------------+
|                         VirtualBox VM : k8s-vbox                                 |
|----------------------------------------------------------------------------------|
|  Linux Guest OS                                                                  |
|                                                                                  |
|  Minikube                                                                        |
|    └─ 建立單節點 Kubernetes Cluster                                              |
|                                                                                  |
|  Kubernetes Control Plane + Node（同一台）                                       |
|    ├─ kube-apiserver                                                             |
|    ├─ kube-scheduler                                                             |
|    ├─ kube-controller-manager                                                    |
|    ├─ etcd                                                                       |
|    ├─ kubelet                                                                    |
|    └─ kube-proxy                                                                 |
|                                                                                  |
|  Container Runtime                                                               |
|    └─ Docker 28.4.0                                                              |
|                                                                                  |
|  CNI 網路                                                                        |
|    └─ bridge CNI                                                                 |
|                                                                                  |
|  Addons                                                                          |
|    ├─ storage-provisioner                                                        |
|    └─ default-storageclass                                                       |
|                                                                                  |
+----------------------------------------------------------------------------------+
                                       |
                                       v
+----------------------------------------------------------------------------------+
|                          Kubernetes Workloads                                    |
|----------------------------------------------------------------------------------|
|  你之後部署的東西會跑在這裡                                                       |
|    ├─ Pod                                                                        |
|    ├─ Deployment                                                                 |
|    ├─ Service                                                                    |
|    └─ Volume / PVC                                                               |
+----------------------------------------------------------------------------------+
```