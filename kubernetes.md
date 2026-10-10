## Minikube
```
 minikube start --driver=virtualbox --container-runtime=containerd --profile=k8s-vbox --no-vtx-check --cpus=2 --memory=4096
 
 minikube stop -p k8s-vbox 
 minikube start -p k8s-vbox --no-vtx-check
 
 minikube delete -p k8s-vbox
```

VM IP
```
minikube ip -p k8s-vbox
```

前端
```
http://[VM IP]:[traefik NodePort]
```

## Secret
```
# Secret
kubectl create namespace angular-local --dry-run=client -o yaml |
  kubectl apply -f -

kubectl create secret generic angular-backend-secret `
  --namespace=angular-local `
  --from-env-file=backend/.env


# 從 Kubernetes 讀取現有 Secret。
# 透過 Controller 的公開憑證加密 Secret。
# 產生 SealedSecret YAML。
# 將結果寫入 infra/k8s/workloads/backend-sealedsecret.yaml。

kubectl get secret angular-backend-secret `
  -n angular-local `
  -o json |
kubeseal `
  --controller-name sealed-secrets-controller `
  --controller-namespace kube-system `
  --format yaml `
  --scope strict `
  > infra/k8s/workloads/backend-sealedsecret.yaml


kubectl apply -f infra/k8s/workloads/backend-sealedsecret.yaml

```

讓 Sealed Secrets 接管現有 Secret

```
kubectl annotate secret angular-backend-secret `
  -n angular-local `
  sealedsecrets.bitnami.com/managed="true"
```
