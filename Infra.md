GitHub Actions 建置容器 image


## ArgoCD

kubectl port-forward svc/argocd-server -n argocd 8080:443

開啟 http://localhost:8080

帳號: admin \
密碼:

```
$base64 = kubectl get secret argocd-initial-admin-secret `
  -n argocd `
  -o jsonpath="{.data.password}"

[System.Text.Encoding]::UTF8.GetString(
  [System.Convert]::FromBase64String($base64)
)
```