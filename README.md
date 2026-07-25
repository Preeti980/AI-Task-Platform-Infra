# Infra — Kubernetes Manifests

Kustomize-based Kubernetes manifests for the AI Task Platform.

## Layout

```
k8s/
├── base/                 # Environment-agnostic resources
│   ├── namespace.yaml
│   ├── frontend/
│   ├── backend/
│   ├── worker/
│   └── kustomization.yaml
└── overlays/
    ├── staging/
    └── production/
```

## Usage

```bash
# Render manifests
kubectl kustomize k8s/overlays/staging

# Apply
kubectl apply -k k8s/overlays/production
```

> Manifests are placeholders — no real workloads defined yet.
