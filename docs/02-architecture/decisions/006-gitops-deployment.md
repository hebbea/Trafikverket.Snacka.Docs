# ADR-006: GitOps Deployment Strategy with ArgoCD and Helm

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, Andreas Hebert  
**Teknisk lead:** Johan Hagman

## Kontext och problem

Vi behöver välja en deployment-strategi för våra .NET microservices som:
- Deployas till Kubernetes (OpenShift) i tre miljöer (dev, test, prod)
- Är automatiserad och reproducerbar
- Ger audit trail och version-kontroll
- Är enkel att rollback vid problem
- Stödjer olika konfiguration per miljö

## Beslut

Vi väljer **GitOps** med följande stack:
- **ArgoCD** för continuous deployment
- **Helm** för pakettering
- **Values-filer** för miljöspecifik konfiguration
- **Bitnami Sealed Secrets** för secrets management

## Alternativ som övervägdes

### 1. Kubectl apply från CI/CD
**Fördelar:**
- Enklast att komma igång
- Direkt deployment

**Nackdelar:**
- Ingen deklarativ state
- CI/CD-pipeline har cluster-access (säkerhetsrisk)
- Svårt att se vad som faktiskt är deployat
- Ingen automatisk drift detection

**Varför inte vald:** Inte skalbart, sämre säkerhet

---

### 2. Jenkins/GitLab CI deployment
**Fördelar:**
- Bekant för många team
- Integrerat i befintlig CI/CD

**Nackdelar:**
- CI-driven istället för Git-driven
- State i CI-system, inte i Git
- Svårare att debugga deployment-problem

**Varför inte vald:** GitOps är modernare approach

---

### 3. Flux (alternativ GitOps-verktyg)
**Fördelar:**
- CNCF-projekt
- Native Kubernetes approach
- Lightweight

**Nackdelar:**
- Mindre användarbas än ArgoCD
- Mindre UI/UX för troubleshooting
- Färre features out-of-the-box

**Varför inte vald:** ArgoCD har bättre UI och fler features

---

## Konsekvenser

### Positiva
- ✅ **Deklarativ state** - Git är single source of truth
- ✅ **Automatisk sync** - ArgoCD kontinuerligt synkar från Git
- ✅ **Audit trail** - All ändringar via Git commits
- ✅ **Enkel rollback** - Git revert och ArgoCD synkar
- ✅ **Drift detection** - ArgoCD upptäcker manuella ändringar
- ✅ **Multi-environment** - Samma process för dev/test/prod
- ✅ **Säkerhet** - Secrets krypterade med Sealed Secrets
- ✅ **UI för troubleshooting** - ArgoCD web UI visar deployment-status

### Negativa
- ⚠️ Kräver ArgoCD-installation och -underhåll
- ⚠️ Learning curve för GitOps-konceptet
- ⚠️ Git blir kritiskt (men det är det ändå)
- ⚠️ Sealed Secrets kräver certificate management

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| ArgoCD down = ingen deployment | ArgoCD HA-setup, monitoring |
| Sealed Secrets cert loss = kan ej dekryptera | Backup av certificates, dokumenterad recovery |
| Fel deployment till prod | Protected branches, RBAC, multi-stage approval |
| Git-repo komprometterat | GitHub/GitLab access control, audit logging |

---

## Implementationsdetaljer

### Repository-struktur
```
snacka-gitops/
├── charts/
│   ├── meeting-service/
│   │   ├── Chart.yaml
│   │   ├── values.yaml              # Default values
│   │   ├── values-dev.yaml          # Dev overrides
│   │   ├── values-test.yaml         # Test overrides
│   │   └── values-prod.yaml         # Prod overrides
│   ├── presence-service/
│   └── ...
├── sealed-secrets/
│   ├── dev/
│   │   └── api-keys-sealed.yaml
│   ├── test/
│   └── prod/
└── argocd-apps/
    ├── dev/
    │   └── meeting-service.yaml     # ArgoCD Application
    ├── test/
    └── prod/
```

---

### ArgoCD Application exempel
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: meeting-service-dev
  namespace: argocd
spec:
  project: snacka
  source:
    repoURL: https://github.com/org/snacka-gitops
    targetRevision: main
    path: charts/meeting-service
    helm:
      valueFiles:
        - values.yaml
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: snacka-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
```

---

### Helm Chart exempel
```yaml
# charts/meeting-service/Chart.yaml
apiVersion: v2
name: meeting-service
version: 1.0.0
appVersion: "1.0.0"

---
# charts/meeting-service/values.yaml
replicaCount: 2

image:
  repository: registry.example.com/snacka/meeting-service
  tag: "latest"
  pullPolicy: Always

service:
  type: ClusterIP
  port: 80

env:
  - name: ASPNETCORE_ENVIRONMENT
    value: Production
  - name: ConnectionStrings__Database
    valueFrom:
      secretKeyRef:
        name: db-connection
        key: connection-string

---
# charts/meeting-service/values-dev.yaml
replicaCount: 1
image:
  tag: "dev-latest"
env:
  - name: ASPNETCORE_ENVIRONMENT
    value: Development
```

---

### Sealed Secrets workflow

**1. Skapa secret:**
```bash
kubectl create secret generic api-key \
  --from-literal=key=my-secret-key \
  --dry-run=client -o yaml > secret.yaml
```

**2. Kryptera med kubeseal:**
```bash
kubeseal -f secret.yaml -o yaml > sealed-secret.yaml
```

**3. Commit till Git:**
```bash
git add sealed-secret.yaml
git commit -m "Add API key for dev"
git push
```

**4. ArgoCD deployar:**
ArgoCD ser ändringen, synkar, Sealed Secrets controller dekrypterar

---

### Deployment-flöde

```
Developer
    ↓
Git commit + push
    ↓
GitHub/GitLab
    ↓
ArgoCD detects change
    ↓
ArgoCD syncs to cluster
    ↓
Kubernetes deploys
    ↓
Prometheus monitors
    ↓
Grafana visualizes
```

---

### CI/CD Pipeline (bygger Docker images)

```yaml
# .github/workflows/build.yml
name: Build and Push

on:
  push:
    branches: [main, develop]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          docker build -t registry.example.com/snacka/meeting-service:${{ github.sha }} .
          docker tag registry.example.com/snacka/meeting-service:${{ github.sha }} \
                     registry.example.com/snacka/meeting-service:latest
      
      - name: Push to registry
        run: docker push registry.example.com/snacka/meeting-service --all-tags
      
      - name: Update GitOps repo
        run: |
          # Update image tag in values.yaml
          git clone https://github.com/org/snacka-gitops
          cd snacka-gitops
          sed -i "s/tag: .*/tag: ${{ github.sha }}/" charts/meeting-service/values-dev.yaml
          git commit -am "Update meeting-service to ${{ github.sha }}"
          git push
```

ArgoCD ser ändringen i GitOps-repo och deployar automatiskt.

---

### Promotion mellan miljöer

**Dev → Test:**
```bash
# Manuell promotion
git checkout main
git pull
cp charts/meeting-service/values-dev.yaml charts/meeting-service/values-test.yaml
# Justera test-specifika värden
git add charts/meeting-service/values-test.yaml
git commit -m "Promote meeting-service to test"
git push
```

**Test → Prod:**
```bash
# Via PR (kräver approval)
git checkout -b promote-to-prod
cp charts/meeting-service/values-test.yaml charts/meeting-service/values-prod.yaml
# Justera prod-specifika värden (replicas, resources, etc)
git add charts/meeting-service/values-prod.yaml
git commit -m "Promote meeting-service to prod"
git push
# Skapa PR, kräver godkännande från 2+ personer
```

---

### Rollback

**Enkel rollback via Git:**
```bash
# Hitta tidigare working commit
git log --oneline

# Revert till tidigare version
git revert <commit-hash>
git push

# ArgoCD synkar automatiskt till tidigare version
```

**Via ArgoCD UI:**
1. Gå till ArgoCD web UI
2. Välj application
3. Klicka "History"
4. Välj tidigare revision
5. Klicka "Rollback"

---

## Säkerhet

### RBAC i ArgoCD
```yaml
# argocd-rbac-cm ConfigMap
policy.csv: |
  p, role:developer, applications, get, snacka/*, allow
  p, role:developer, applications, sync, snacka/dev-*, allow
  p, role:ops, applications, *, snacka/*, allow
  p, role:ops, applications, sync, snacka/prod-*, allow
  
  g, andreas.hebert@example.com, role:ops
  g, johan.hagman@example.com, role:ops
  g, developers-team, role:developer
```

### Git branch protection
- **main branch:** Kräver PR + 2 approvals för prod-ändringar
- **develop branch:** Kräver PR + 1 approval för test-ändringar
- **feature branches:** Fritt att pusha för dev-deployment

### Sealed Secrets certificate backup
```bash
# Backup certificates
kubectl get secret -n kube-system sealed-secrets-key -o yaml > sealed-secrets-key.yaml

# Lagra säkert (ex: Azure Key Vault, vault)
# Dokumentera recovery-process
```

---

## Monitoring och Alerting

### ArgoCD Metrics
- Application sync status
- Sync duration
- Sync failures
- Resource health

**Grafana Dashboard:** ArgoCD-dashboard (redan finns i klustret)

### Alerts
```yaml
# Prometheus alert
- alert: ArgoCD SyncFailed
  expr: argocd_app_sync_status{sync_status="OutOfSync"} > 0
  for: 5m
  annotations:
    summary: "ArgoCD sync failed for {{ $labels.name }}"
```

---

## Dokumentation och Training

### Runbooks
- [ ] Skapa runbook: "Deploy ny service med ArgoCD"
- [ ] Skapa runbook: "Rollback deployment"
- [ ] Skapa runbook: "Sealed Secrets certificate rotation"
- [ ] Skapa runbook: "Troubleshoot ArgoCD sync issues"

### Team Training
- [ ] GitOps-koncept workshop (2h)
- [ ] ArgoCD hands-on session (2h)
- [ ] Sealed Secrets training (1h)

---

## Success Criteria

- ✅ All deployments sker via ArgoCD (ingen manuell kubectl apply)
- ✅ All secrets är Sealed Secrets (inga plaintext secrets i Git)
- ✅ Rollback tar <5 minuter
- ✅ Deployment-status synlig i ArgoCD UI
- ✅ Drift detection fungerar (manuella ändringar återställs)

---

## Framtida förbättringar (v2+)

- **Progressive Delivery:** Canary deployments med Argo Rollouts
- **Preview Environments:** Automatiska feature-branch-miljöer
- **Policy-as-Code:** OPA/Gatekeeper för policy enforcement
- **Multi-cluster:** ArgoCD ApplicationSet för deployment till flera kluster

---

## Länkar

- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Helm Documentation](https://helm.sh/docs/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
- [GitOps Principles](https://opengitops.dev/)

---

*Senast uppdaterad: 2025-02-11*
