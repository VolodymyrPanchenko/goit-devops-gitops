# GitOps-репозиторій GoIT DevOps

Helm-чарт Django-застосунку із заняття 7 GoIT DevOps, який повторно використовується для занять 8–9.

- Чарт: `charts/django-app`.
- Гілка для GitOps: `main`.
- Jenkins збирає застосунок із `VolodymyrPanchenko/goit_devops`, публікує образ в ECR, а потім зберігає тут коміт зі зміною лише `image.tag` у `charts/django-app/values.yaml`.
- Argo CD стежить за цим чартом у гілці `main` та автоматично синхронізує його в наявному кластері EKS, у просторі імен `default`, з ім'ям релізу `django-app`.
- PostgreSQL, його Secret `postgres` і Metrics Server є наявними залежностями у кластері; цей чарт їх не встановлює.

Спочатку чарт скопійовано без змін, зокрема з тегом образу `1.1`. Токен GitHub потрібно зберігати в облікових даних Jenkins, а не в цьому репозиторії.

Локальні перевірки:

```sh
helm lint ./charts/django-app --strict
helm template django-app ./charts/django-app --namespace default
```

Argo CD налаштовано: Application `django-app` автоматично синхронізує чарт із гілки `main`; увімкнено `prune` та `selfHeal`. Застосунок перебуває під керуванням Argo CD, тому не розгортайте цей чарт окремо вручну.
