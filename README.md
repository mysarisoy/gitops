# Nginx GitOps Project

Best practice'lere uygun Kubernetes üzerinde Nginx deployment projesi.

## Yapı

```
.
├── k8s/
│   ├── base/                    # Base manifest dosyaları
│   │   ├── namespace.yaml       # Namespace, ConfigMap, ServiceAccount, PDB
│   │   ├── deployment.yaml      # Nginx Deployment
│   │   ├── service.yaml         # Service ve Ingress
│   │   └── kustomization.yaml   # Base Kustomize config
│   └── overlays/
│       ├── dev/                 # Development environment
│       │   ├── kustomization.yaml
│       │   └── namespace.yaml
│       ├── test/                # Test environment
│       │   ├── kustomization.yaml
│       │   └── namespace.yaml
│       └── prod/               # Production environment
│           ├── kustomization.yaml
│           └── namespace.yaml
└── argocd/                     # ArgoCD Applications
    ├── dev-app.yaml
    ├── test-app.yaml
    ├── prod-app.yaml
    └── nginx-appset.yaml       # ApplicationSet
```

## Environment Özellikleri

| Environment | Replica | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-------------|---------|-------------|-----------|----------------|---------------|
| Dev         | 1       | 50m         | 250m      | 64Mi           | 128Mi         |
| Test        | 2       | 100m        | 500m      | 128Mi          | 256Mi         |
| Prod        | 3       | 200m        | 1000m     | 256Mi          | 512Mi         |

## Kullanım

### Kustomize ile build etme

```bash
# Dev environment
kubectl kustomize k8s/overlays/dev

# Test environment
kubectl kustomize k8s/overlays/test

# Prod environment
kubectl kustomize k8s/overlays/prod
```

### ArgoCD ile deploy

```bash
# ApplicationSet oluştur
kubectl apply -f argocd/nginx-appset.yaml

# Veya tek tek uygulamalar
kubectl apply -f argocd/dev-app.yaml
kubectl apply -f argocd/test-app.yaml
kubectl apply -f argocd/prod-app.yaml
```

## Best Practices Uygulandı

- ✅ Kustomize ile environment-specific configuration
- ✅ Ayrı namespace'ler (dev/test/prod)
- ✅ Resource limits ve requests
- ✅ Liveness ve Readiness probe'lar
- ✅ PodDisruptionBudget
- ✅ ServiceAccount
- ✅ RollingUpdate strategy
- ✅ Revision history limit
- ✅ ArgoCD automated sync
- ✅ GitOps workflow

## Notlar

- ArgoCD repo URL'ini kendi repository'nize göre güncelleyin
- Ingress için nginx-ingress controller kurulu olmalı
- SSL için prod ortamında sertifika eklenebilir
