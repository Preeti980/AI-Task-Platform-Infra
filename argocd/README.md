# Argo CD

GitOps deployment for the AI Task Platform.

## Files

- `application-production.yaml` — Argo CD `Application` that continuously syncs
  `infra/k8s/overlays/production` (Kustomize) into the `ai-task-platform`
  namespace, with automated sync, self-heal, prune, and namespace creation.

## Prerequisites

- A Kubernetes cluster with **Argo CD installed** (in the `argocd` namespace).
- This repository reachable by Argo CD (public, or a configured private repo).

## Deploy

1. Set the real repo URL in `application-production.yaml` (`spec.source.repoURL`).
2. Register the Application with Argo CD:

   ```bash
   kubectl apply -n argocd -f infra/argocd/application-production.yaml
   ```

3. Watch it sync:

   ```bash
   argocd app get ai-task-platform-production
   # or force an immediate sync:
   argocd app sync ai-task-platform-production
   ```

Argo CD renders the production overlay and applies it; thereafter every commit to
the tracked revision is reconciled automatically.

## Remove

```bash
kubectl delete -n argocd -f infra/argocd/application-production.yaml
```

The `resources-finalizer.argocd.argoproj.io` finalizer cascades the deletion to the
deployed workloads.
