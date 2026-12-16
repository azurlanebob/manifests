# azurlanebob/manifests — Kubernetes GitOps Source of Truth

本倉庫為 **ArgoCD 唯一監控來源 (Single Source of Truth)**，存放所有環境（OrbStack 本地 K8s / AWS EKS）的基礎設施與微服務部署配置。

> **安全鐵則**：本倉庫為 `Public`，嚴禁提交任何明文密鑰、Token 或 K8s `Secret` 實例。所有機密皆由 **Infisical Kubernetes Operator** 從 Infisical Cloud 自動同步進叢集記憶體。

---

## 目錄結構

```text
.
├── argocd/                     # ArgoCD AppProject 與 Application 定義
├── infrastructure/
│   ├── namespaces/             # 叢集 Namespaces (infra / azurlane-uat / azurlane-prod)
│   ├── redis-sentinel/         # 3 節點高可用 Redis + Sentinel StatefulSet
│   ├── cloudflared/            # Cloudflare Tunnel Pod (azurlane.uk 加密入口)
│   └── infisical/              # InfisicalSecret CRD 同步範本
└── apps/
    ├── base/                   # 微服務共用 K8s Base Manifests
    └── overlays/
        ├── uat/                # UAT 環境（GitHub Actions CI 自動更新 Image Tag）
        └── prod/               # Production 環境（人工審核 PR 升級版號）
```

---

## 本地 OrbStack K8s 啟動順序

1. 確認 OrbStack Kubernetes 已啟動：
   ```bash
   kubectl get nodes
   ```
2. 安裝基礎 Namespaces 與 Redis Sentinel 3 節點：
   ```bash
   kubectl apply -k infrastructure/namespaces
   kubectl apply -k infrastructure/redis-sentinel
   ```
3. 安裝 ArgoCD 並套用 GitOps Application（正式接管自動化部署）：
   ```bash
   kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl apply -f argocd/project.yaml
   kubectl apply -f argocd/infra-app.yaml
   kubectl apply -f argocd/apps-uat.yaml
   # Ready when promoting verified UAT tags to Production:
   kubectl apply -f argocd/apps-prod.yaml
   ```
4. 安裝 Infisical Kubernetes Operator（將 Infisical Cloud 機密同步至 K8s `Secret`），再啟用 `infrastructure/cloudflared`。
