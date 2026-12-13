# GoIT DevOps GitOps repository

Helm chart for the Django application from GoIT DevOps lesson 7, reused for lessons 8-9.

- Chart: `charts/django-app`.
- GitOps branch: `main`.
- Jenkins builds the application from `VolodymyrPanchenko/goit_devops`, pushes the image to ECR, then commits only `image.tag` in `charts/django-app/values.yaml` here.
- Argo CD will watch this chart on `main` and deploy it to the existing EKS cluster, namespace `default`, with release name `django-app`.
- PostgreSQL, its `postgres` Secret and Metrics Server are existing cluster dependencies; this chart does not install them.

The chart is initially copied without changes, including image tag `1.1`. The GitHub token belongs in Jenkins Credentials, never in this repository.

Local checks:

```sh
helm lint ./charts/django-app --strict
helm template django-app ./charts/django-app --namespace default
```

Argo CD is not configured yet. Do not deploy this chart separately once Argo CD manages the application.