## Minikube
```
 minikube start --driver=virtualbox --container-runtime=containerd --profile=k8s-vbox --no-vtx-check --cpus=2 --memory=4096
 
 minikube stop -p k8s-vbox 
 minikube start -p k8s-vbox --no-vtx-check
 
 minikube delete -p k8s-vbox
```

## Secret
```
kubectl create namespace angular-local --dry-run=client -o yaml |
  kubectl apply -f -

kubectl create secret generic angular-backend-secret `
  --namespace=angular-local `
  --from-env-file=backend/.env



kubectl get secret angular-backend-secret `
  -n angular-local `
  -o json |
kubeseal `
  --controller-name sealed-secrets-controller `
  --controller-namespace kube-system `
  --format yaml `
  --scope strict `
  > infra/k8s/workloads/backend-sealedsecret.yaml

```