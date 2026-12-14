# pagos-api

Repo "de aplicación" de la POC GitOps. No tiene código propio ni manifiestos de Kubernetes:
el `Dockerfile` es solo un `FROM` de podinfo. Cada merge a `main` construye una imagen
(tag = SHA corto) y la promueve dev → qa → uat → prod editando el overlay en `gitops-apps`.

## Archivos

- `Dockerfile`: solo `FROM ghcr.io/stefanprodan/podinfo:6.17.0` (sin código propio).
- `VERSION` / `CHANGELOG.md`: editarlos y fusionar a `main` genera un release nuevo.
- `.github/workflows/ci.yml`: en cada push a `main`, build multi-arch una sola vez (tag = SHA corto) y despliegue en dev. Ahí termina.
- `.github/workflows/promover.yml`: manual (Actions → promover). Lleva a qa (tag elegido o el de dev), uat (el de qa) o prod (el de uat), con aprobación del environment.
- `.github/workflows/promote.yml`: reutilizable; con el bot abre el PR del tag en `gitops-apps` (dev se fusiona solo).

Configuración del repo: variable `BOT_CLIENT_ID` (client ID de la GitHub App `poc-argocd-bot`), secret `BOT_APP_PRIVATE_KEY`,
environments `qa`, `uat`, `prod` con reviewer (`dev` lo crea el primer run, sin protección).
