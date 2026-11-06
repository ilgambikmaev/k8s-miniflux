# Miniflux + CloudNativePG на k3s

Приложение: Miniflux (RSS-ридер), 3 копии. База: PostgreSQL через CloudNativePG (мастер + реплика). Бэкапы в S3-хранилище RustFS (по расписанию). Чарт: helm.

## 1. k3s и helm

    curl -sfL https://get.k3s.io | sh -
    mkdir -p ~/.kube
    sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
    sudo chown $USER ~/.kube/config
    export KUBECONFIG=~/.kube/config
    curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

## 2. Оператор CNPG (helm)

    helm repo add cnpg https://cloudnative-pg.github.io/charts
    helm repo update
    helm install cnpg cnpg/cloudnative-pg -n cnpg-system --create-namespace

## 3. cert-manager и плагин Barman Cloud (нужны для бэкапов)

    kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.20.0/cert-manager.yaml
    kubectl rollout status deployment -n cert-manager cert-manager-webhook
    helm upgrade --install plugin-barman-cloud --namespace cnpg-system \
      --set image.tag=v0.14.0 --set sidecarImage.tag=v0.14.0 cnpg/plugin-barman-cloud
    kubectl -n cnpg-system rollout status deploy/plugin-barman-cloud

## 4. S3-хранилище (RustFS) и бакет

    kubectl apply -f manifests/01-rustfs.yaml
    kubectl run awscli --restart=Never --image=amazon/aws-cli \
      --env=AWS_ACCESS_KEY_ID=rustfsadmin --env=AWS_SECRET_ACCESS_KEY=rustfsadmin123 \
      --env=AWS_DEFAULT_REGION=us-east-1 \
      --command -- aws --endpoint-url http://rustfs:9000 s3 mb s3://pg-backups
    kubectl delete pod awscli

## 5. Postgres (мастер + реплика), хранилище бэкапов, расписание

    kubectl apply -f manifests/02-postgres.yaml
    kubectl get cluster pg

## 6. Приложение (helm-чарт, 3 копии)

    helm install miniflux ./chart
    kubectl get pods
    kubectl port-forward svc/miniflux 8080:8080

Открыть http://localhost:8080 (логин admin, пароль из chart/values.yaml).
Число копий: `replicaCount` в chart/values.yaml.

## 7. Проверки

Ручной бэкап:

    kubectl apply -f manifests/03-backup-test.yaml
    kubectl get backup

Отказоустойчивость:

    kubectl get cluster pg -o jsonpath='{.status.currentPrimary}{"\n"}'
    kubectl delete pod <имя мастера>
    kubectl get cluster pg

Мастером становится реплика, старый мастер возвращается как реплика. Приложение продолжает работать.

## Примечания

- Пароли в репозитории учебные.
- RustFS использует emptyDir: данные бэкапов пропадут при пересоздании пода. Для продакшена нужен постоянный диск.
- Образы MinIO удалены с Docker Hub, поэтому вместо него RustFS.
