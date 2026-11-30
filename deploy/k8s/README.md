# Ручне розгортання мікросервісів у Kubernetes (`deploy/k8s/`)

У цій директорії знаходяться власноруч створені YAML-маніфести для розгортання **API Gateway (`gateway`)** та **Catalog Service (`catalog-api`)** у локальному кластері Kubernetes (Docker Desktop) із використанням:
- багатоетапних Dockerfile ([Services/Catalog/Catalog.Api/Dockerfile](../../Services/Catalog/Catalog.Api/Dockerfile), [Platform.ApiGateway/Dockerfile](../../Platform.ApiGateway/Dockerfile));
- двох реплік (`replicas: 2`) та `imagePullPolicy: IfNotPresent`;
- перевірок здоров'я з Лаб. 07 (`/health/live`, `/health/ready`, `/health/startup`), відкритих в усіх середовищах (`Production` включно);
- внутрішнього Service Discovery через Kubernetes DNS (`ClusterIP` Service);
- винесення нечутливих налаштувань у `ConfigMap`, а паролів, рядків підключення та ключа підпису JWT (Лаб. 09) — у Kubernetes `Secret` поза репозиторієм.

---

## 1. Збірка Docker-образів (із кореня репозиторію)

```bash
docker build -t catalog-api:v1 -f Services/Catalog/Catalog.Api/Dockerfile .
docker build -t gateway:v1 -f Platform.ApiGateway/Dockerfile .
```

> У Docker Desktop зібрані локально образи одразу доступні кластеру Kubernetes, тому в Deployment зазначено `imagePullPolicy: IfNotPresent`.

---

## 2. Створення Secrets поза репозиторієм (`kubectl create secret`)

Секрети **не зберігаються** у YAML-файлах репозиторію. Перед застосуванням маніфестів створіть їх напряму в кластері:

### Linux / macOS (bash)
```bash
export CATALOG_DB="Server=sqlserver,1433;Database=CatalogDb;User Id=sa;Password=<STRONG_SQL_PASSWORD>;TrustServerCertificate=True;"
export RABBITMQ_URI="amqp://guest:<RABBITMQ_PASSWORD>@messaging:5672"
export JWT_SECRET_KEY="<JWT_SIGNING_KEY_MIN_32_CHARS_FROM_LAB09>"

kubectl create secret generic catalog-secrets \
  --from-literal=ConnectionStrings__CatalogDb="$CATALOG_DB" \
  --from-literal=ConnectionStrings__messaging="$RABBITMQ_URI" \
  --from-literal=Jwt__SecretKey="$JWT_SECRET_KEY"

kubectl create secret generic gateway-secrets \
  --from-literal=Jwt__SecretKey="$JWT_SECRET_KEY"
```

### Windows (PowerShell)
```powershell
$env:CATALOG_DB = "Server=sqlserver,1433;Database=CatalogDb;User Id=sa;Password=<STRONG_SQL_PASSWORD>;TrustServerCertificate=True;"
$env:RABBITMQ_URI = "amqp://guest:<RABBITMQ_PASSWORD>@messaging:5672"
$env:JWT_SECRET_KEY = "<JWT_SIGNING_KEY_MIN_32_CHARS_FROM_LAB09>"

kubectl create secret generic catalog-secrets `
  --from-literal=ConnectionStrings__CatalogDb="$env:CATALOG_DB" `
  --from-literal=ConnectionStrings__messaging="$env:RABBITMQ_URI" `
  --from-literal=Jwt__SecretKey="$env:JWT_SECRET_KEY"

kubectl create secret generic gateway-secrets `
  --from-literal=Jwt__SecretKey="$env:JWT_SECRET_KEY"
```

> **Примітка щодо безпеки:** за замовчуванням значення в Kubernetes `Secret` лише закодовані у Base64 (`kubectl get secret gateway-secrets -o yaml`), а не зашифровані. У production-кластерах увімкніть Encryption at Rest для `etcd` та інтегруйте зовнішні сховища секретів (HashiCorp Vault, Azure Key Vault або External Secrets Operator).

---

## 3. Застосування маніфестів

```bash
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/catalog-api-deployment.yaml -f deploy/k8s/catalog-api-service.yaml
kubectl apply -f deploy/k8s/gateway-deployment.yaml -f deploy/k8s/gateway-service.yaml

kubectl get pods,services,configmaps,secrets
kubectl describe pod -l app=catalog-api
```

---

## 4. Перевірка маршрутизації через port-forward і Kubernetes DNS

```bash
# Прокидання порту 8080 комп'ютера на порт 80 сервісу gateway (який веде на containerPort 8080)
kubectl port-forward service/gateway 8080:80

# Перевірка liveness/readiness проб (доступні без токена в Production)
curl http://localhost:8080/health/live
curl http://localhost:8080/health/ready

# Запит через API Gateway -> DNS http://catalog-api -> Catalog.Api
curl -H "Authorization: Bearer <ACCESS_TOKEN>" http://localhost:8080/api/products

# Перегляд логів Gateway для підтвердження маршрутизації на catalog-api
kubectl logs deploy/gateway | grep catalog
```

---

## 5. Контрольні перевірки відмовостійкості та конфігурації

1. **Самовиправлення Deployment (Self-Healing):**
   ```bash
   kubectl delete pod <catalog-api-pod-name>
   kubectl get pods -l app=catalog-api -w
   ```
   Deployment негайно створює новий под, підтримуючи `replicas: 2`.

2. **Поведінка Readiness vs Liveness при зупинці БД:**
   - При недоступності `sqlserver` проба `readinessProbe` (`/health/ready`) повертає `503 Service Unavailable`, под переходить у стан `0/1 Running (NotReady)` і виключається з балансування `Service/catalog-api`.
   - Проба `livenessProbe` (`/health/live`) перевіряє лише тег `"live"` (`self`), тому под **не перезапускається** без потреби.

3. **Оновлення ConfigMap:**
   Зміни в `ConfigMap`, підключеному через `envFrom`, набувають чинності після перезапуску подів:
   ```bash
   kubectl apply -f deploy/k8s/configmap.yaml
   kubectl rollout restart deploy/gateway
   ```

---

## 6. Порівняння Aspirate (`Platform.AppHost/aspirate-output/`) і ручних маніфестів (`deploy/k8s/`)

| Аспект | Aspir8 / Aspirate (`aspirate-output/`) | Ручні маніфести (`deploy/k8s/`) |
| :--- | :--- | :--- |
| **Швидкість старту** | Миттєва генерація всіх 15 компонентів платформи з `AppHost.cs` + `kustomization.yaml`. | Потребує ручного опису кожного `Deployment`, `Service`, `ConfigMap`. |
| **Збірка образів** | Використовує вбудований у .NET SDK контейнерний паблішер (`dotnet publish /t:PublishContainer`). | Явні багатоетапні `Dockerfile` з повним контролем кешування шарів `restore`. |
| **Масштабування та проби** | Базово `replicas: 1`, потребує додаткового патчингу Kustomize для тонкого налаштування проб і лімітів. | Явні `replicas: 2`, `startupProbe`, `livenessProbe` (`/health/live`), `readinessProbe` (`/health/ready`), `resources.requests/limits`. |
| **Керування секретами** | Підтримує шифрування через інтерактивний пароль `aspirate generate` (файл стану не комітиться в Git). | Секрети створюються окремо командою `kubectl create secret` і підключаються через `envFrom.secretRef`. |
| **Застосування** | `aspirate apply` або `kubectl apply -k Platform.AppHost/aspirate-output`. | `kubectl apply -f deploy/k8s/`. |
