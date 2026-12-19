# Django GitOps — Final Project

**Автор:** Vasyl Kutsar<br>
**Гілка:** `final-project`

Репозиторій містить Helm Chart для автоматизованого розгортання
Django-застосунку в Amazon EKS за допомогою Argo CD.

## Пов'язані репозиторії

| Репозиторій | Призначення |
|---|---|
| [linux-devops-homework](https://github.com/kutsarvasya/linux-devops-homework/tree/final-project) | Terraform, AWS-інфраструктура, Django, Dockerfile та Jenkins Pipeline |
| [django-gitops](https://github.com/kutsarvasya/django-gitops/tree/final-project) | Конфігурація розгортання застосунку через Helm та Argo CD |

## Процес CI/CD

1. Jenkins отримує вихідний код із GitHub.
2. Kaniko збирає Docker-образ Django.
3. Jenkins публікує образ в Amazon ECR.
4. Jenkins оновлює `image.repository` та `image.tag` у `values.yaml`.
5. Argo CD виявляє зміни в GitOps-репозиторії.
6. Kubernetes запускає міграції бази даних.
7. Після успішних міграцій оновлюється Deployment.

## Структура Helm Chart

| Файл | Призначення |
|---|---|
| `charts/django-app/Chart.yaml` | Метадані Helm Chart |
| `charts/django-app/values.yaml` | Параметри конфігурації |
| `templates/configmap.yaml` | Несекретні змінні середовища |
| `templates/deployment.yaml` | Розгортання Django |
| `templates/service.yaml` | Внутрішній Kubernetes Service |
| `templates/hpa.yaml` | Горизонтальне масштабування |
| `templates/migration-job.yaml` | Виконання міграцій Django |

## Параметри розгортання

| Параметр | Значення |
|---|---|
| Namespace | `django-app` |
| Service type | `ClusterIP` |
| Service port | `80` |
| Container port | `8000` |
| Minimum replicas | `2` |
| Maximum replicas | `6` |
| CPU utilization target | `70%` |
| Deployment strategy | `RollingUpdate` |
| Database | Amazon RDS PostgreSQL |

## Порядок синхронізації Argo CD

| Sync Wave | Ресурс |
|---|---|
| `-2` | ConfigMap |
| `-1` | Job для міграцій Django |
| `0` | Deployment, Service, HPA |

Міграції виконуються через Argo CD Sync Hook командою
`python manage.py migrate --noinput`.

## Безпека

- Запуск контейнерів від непривілейованого користувача UID 10001.
- Файлова система контейнерів доступна лише для читання.
- Заборонено підвищення привілеїв.
- Вимкнено автоматичне монтування Service Account Token.
- Підключення до PostgreSQL через SSL із режимом `verify-full`.
- Паролі та секретні ключі зберігаються поза Git.

Перед першою синхронізацією необхідно створити Kubernetes Secret
`django-app-secrets` у namespace `django-app` з такими ключами:

- `DJANGO_SECRET_KEY`
- `POSTGRES_HOST`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`

## Перевірки стану застосунку

| Endpoint | Призначення |
|---|---|
| `/health/live/` | Перевірка працездатності Django |
| `/health/ready/` | Перевірка доступності PostgreSQL |

## Локальна перевірка Helm Chart

```bash
helm lint charts/django-app

helm template django-app charts/django-app \
  --namespace django-app
```

## Перевірка після розгортання

```bash
kubectl get all -n django-app

kubectl get hpa -n django-app

kubectl get jobs -n django-app

kubectl rollout status deployment/django-app -n django-app
```

Для локального доступу до застосунку:

```bash
kubectl port-forward -n django-app svc/django-app 8000:80
```

Застосунок доступний за адресою http://localhost:8000.

## Керування версіями

Початкове значення `final-project-django:local` використовується
для локальної перевірки Helm Chart.

Перед першою синхронізацією Argo CD Jenkins має опублікувати
образ в Amazon ECR та оновити його адресу й тег у `values.yaml`.

Формат тегу образу — `<git-commit-sha-12>-<build-number>`.
