# asr-p8-gitops

Repositorio GitOps de la Práctica 8 (ENTREGA 2) de Arquitectura de Servicios de Red.

- `k8s/`: estado deseado de la aplicación Flask + Redis (namespace `gitops`).
- `argocd/application.yaml`: Application de ArgoCD que sincroniza `k8s/` con sincronización
  automática, `prune` y `selfHeal`.

Cualquier cambio que se haga en `main` lo aplica ArgoCD en el clúster; el webhook de GitHub
avisa a ArgoCD en cada `push` para que sincronice al momento.
