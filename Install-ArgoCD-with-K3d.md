
## Created K3d

```bash
/infra/k3d/argocd$ k3d cluster create --config argocd-conf.yaml --servers-memory 2GB --agents-memory 2GB
```

## Install Ingress

```bash
$ helm repo add ingress-nginx  https://kubernetes.github.io/ingress-nginx
$ helm search repo ingress-nginx
$ helm install ingress-nginx ingress-nginx/ingress-nginx --version 4.8.3 --namespace ingress-nginx --create-namespace
$ kubectl get all -n ingress-nginx
```

## Install ArgoCD

```bash
$ helm repo add argo https://argoproj.github.io/argo-helm
$ helm repo update argo
$ helm search repo argo
/infra/k3d/argocd$ helm install argo-cd argo/argo-cd --version 5.51.6 -n argo --create-namespace -f values.yaml
NAME: argo-cd
LAST DEPLOYED: Sat Dec 23 11:02:01 2023
NAMESPACE: argo
STATUS: deployed
REVISION: 1
NOTES:
In order to access the server UI you have the following options:

1. kubectl port-forward service/argo-cd-argocd-server -n argo 8080:443

    and then open the browser on http://localhost:8080 and accept the certificate

2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-1-ssl-passthrough
      - Set the `configs.params."server.insecure"` in the values file and terminate SSL at your ingress: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-2-multiple-ingress-objects-and-hosts


After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

kubectl -n argo get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

(You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli)
```

獲取初始密碼

```bash
$ kubectl -n argo get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
SyrZwhGGuVYMVhLc
```
依據 `argocd-conf.yaml` 定義了 8443 對外的 port 號。瀏覽 https://argo.cch.com:8443/ 即可有登入畫面，登入帳號與密碼預設是 `admin/SyrZwhGGuVYMVhLc`。