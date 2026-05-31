# Kubernetes Lab: Messager

Лабораторная работа по развёртыванию микросервисного приложения Messager в Kubernetes с использованием Kustomize, S3 CSI и Argo CD.

## Структура проекта

```text
lab-k8s-messager/
├── argocd/
│   └── application.yaml
└── k8s/
    ├── base/
    │   ├── bff.yaml
    │   ├── configmap.yaml
    │   ├── frontend.yaml
    │   ├── message-service.yaml
    │   ├── migrate-messages-job.yaml
    │   ├── migrate-users-job.yaml
    │   ├── minio.yaml
    │   ├── namespace.yaml
    │   ├── postgres-pvc.yaml
    │   ├── postgres.yaml
    │   ├── secret.yaml
    │   ├── storage.yaml
    │   └── user-service.yaml
    └── overlays/
        ├── dev/
        │   └── kustomization.yaml
        └── prod/
            └── kustomization.yaml
```

## Что разворачивается

В Kubernetes разворачиваются следующие компоненты:

* `frontend` — веб-интерфейс приложения;
* `bff` — API-шлюз;
* `user-service` — сервис пользователей;
* `message-service` — сервис сообщений и загрузки файлов;
* `postgres` — база данных;
* `minio` — S3-совместимое хранилище;
* `migrate-users` и `migrate-messages` — Jobs для применения миграций через Goose.

## Хранилище файлов

Для загрузки файлов используется S3 CSI-монтирование.
`message-service` получает PVC `message-uploads-pvc` и монтирует его в директорию:

```text
/app/uploads
```

В качестве S3-совместимого хранилища используется MinIO.

## Node Affinity

В манифестах настроены правила размещения Pod'ов:

* `postgres` и `minio` размещаются на нодах с label `workload=system`;
* прикладные сервисы размещаются на нодах с label `workload=app`;
* `message-service` дополнительно имеет soft-предпочтение для нод с label `disk=fast`.

Перед запуском необходимо проставить label на ноды кластера, например:

```bash
kubectl label node <system-node> workload=system
kubectl label node <app-node> workload=app
kubectl label node <fast-node> disk=fast
```

## Kustomize overlays

В проекте есть два окружения:

```bash
kubectl kustomize lab-k8s-messager/k8s/overlays/dev
kubectl kustomize lab-k8s-messager/k8s/overlays/prod
```

`dev` использует базовую конфигурацию.
`prod` отличается namespace, количеством реплик, ресурсами и параметрами хранилища.

## Argo CD

Argo CD Application находится в:

```text
lab-k8s-messager/argocd/application.yaml
```

Применение:

```bash
kubectl apply -f lab-k8s-messager/argocd/application.yaml
```

В Application включена автоматическая синхронизация:

* `automated`;
* `prune`;
* `selfHeal`.

После применения в Argo CD приложения должны перейти в состояние `Synced` и `Healthy`.

## Инструкция по запуску

### 1. Требования

Для запуска необходим Kubernetes-кластер с установленными:

* `kubectl`;
* `kustomize` или поддержкой `kubectl kustomize`;
* Argo CD;
* S3 CSI driver, используемый в `k8s/base/storage.yaml`.

### 2. Подготовка нод

Перед запуском нужно проставить label на ноды кластера:

```bash
kubectl label node <system-node> workload=system
kubectl label node <app-node> workload=app
kubectl label node <fast-node> disk=fast
```

`postgres` и `minio` запускаются на нодах с `workload=system`.

Прикладные сервисы запускаются на нодах с `workload=app`.

`message-service` дополнительно предпочитает ноды с `disk=fast`.

### 3. Проверка сборки Kustomize

Перед применением манифестов нужно проверить, что оба overlay собираются:

```bash
kubectl kustomize lab-k8s-messager/k8s/overlays/dev
kubectl kustomize lab-k8s-messager/k8s/overlays/prod
```

Если команды выполняются без ошибок, конфигурация Kubernetes собрана корректно.

### 4. Запуск через Argo CD

Argo CD Application находится в файле:

```text
lab-k8s-messager/argocd/application.yaml
```

Перед применением нужно проверить, что в `application.yaml` указан корректный репозиторий:

```yaml
repoURL: https://github.com/olgo-d/Kubernetes_laba.git
targetRevision: master
path: lab-k8s-messager/k8s/overlays/dev
```

Для prod окружения путь должен быть:

```yaml
path: lab-k8s-messager/k8s/overlays/prod
```

Применить Argo CD Application:

```bash
kubectl apply -f lab-k8s-messager/argocd/application.yaml
```

### 5. Проверка Argo CD

Проверить созданные приложения:

```bash
kubectl get applications -n argocd
```

Ожидаемый результат: приложения находятся в состоянии `Synced` и `Healthy`.

### 6. Проверка Kubernetes-ресурсов

Проверить Pod’ы dev окружения:

```bash
kubectl get pods -n messager
```

Проверить Pod’ы prod окружения:

```bash
kubectl get pods -n messager-prod
```

Проверить сервисы:

```bash
kubectl get svc -n messager
kubectl get svc -n messager-prod
```

Проверить PersistentVolumeClaim для S3 CSI:

```bash
kubectl get pvc -n messager
kubectl get pvc -n messager-prod
```

Проверить Jobs миграций:

```bash
kubectl get jobs -n messager
kubectl get jobs -n messager-prod
```

### 7. Доступ к приложению

Для локальной проверки frontend можно использовать port-forward:

```bash
kubectl port-forward svc/frontend 8080:80 -n messager
```

После этого frontend будет доступен по адресу:

```text
http://localhost:8080
```

Также можно проверить BFF напрямую:

```bash
kubectl port-forward svc/bff 8081:8080 -n messager
```

### 8. Ожидаемый результат

После запуска должны быть выполнены следующие условия:

* все Pod’ы находятся в состоянии `Running` или `Completed`;
* Jobs миграций завершены успешно;
* `frontend`, `bff`, `user-service` и `message-service` работают в кластере;
* `message-service` использует PVC, подключенный через S3 CSI;
* Argo CD автоматически синхронизирует приложения;
* dev и prod окружения собираются через Kustomize.
