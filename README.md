# pagos-api

Repo "de aplicación" de la POC GitOps. No tiene código propio ni manifiestos de Kubernetes:
el `Dockerfile` es solo un `FROM` de podinfo. Cada merge a `main` construye una imagen
(tag = SHA corto) y la promueve dev → qa → uat → prod editando el overlay en `gitops-apps`.
