# ADR-006: GitOps Deployment Strategy with ArgoCD

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, teamet  
**Teknisk lead:** Johan Hagman (DevOps Lead)

## Kontext och problem

Vi behöver en deployment-strategi för att:
- Deploya .NET microservices till Kubernetes (OpenShift)
- Hantera 3 miljöer: utveckling, produktionstest, produktion
- Säkerställa reproducerbarhet och traceability
- Minimera manuella steg
- Möjliggöra snabb rollback vid problem

## Beslut

Vi använder **GitOps med ArgoCD** för deployment av alla microservices.

### Deployment-flöde

```
Developer → Git Push → GitHub/Azure DevOps
                            ↓
                    CI Pipeline (GitHub Actions)
                            ↓
                    Build Docker Image
                            ↓
                    Push to Container Registry
                            ↓
                    Update Helm values in Git
                            ↓
                    ArgoCD detects change
                            ↓
                    ArgoCD syncs to Kubernetes
                            ↓
                    Application deployed
```

### Teknisk stack

**GitOps-verktyg:** ArgoCD (redan uppsatt i kluster)  
**Packaging:** Helm charts  
**Configuration:** Values-filer per miljö  
**Git repository:** Separata repos för app-kod och Helm charts (eller monorepo)

## Alternativ som övervägdes

### 1. Manuell kubectl apply
**Fördelar:**
- Enklast att börja med
- Ingen extra tooling

**Nackdelar:**
- Inte reproducerbart
- Ingen audit trail
- Risk för drift mellan miljöer
- Manuellt och felbenäget

**Varför inte vald:** Skalas inte, för riskabelt för produktion

---

### 2. CI/CD med kubectl (GitHub Actions → kubectl)
**Fördelar:**
- Automatiserat
- Relativt enkelt
- Funkar med befintlig CI

**Nackdelar:**
- "Push"-baserat (mindre säkert)
- CI behöver Kubernetes-credentials
- Svårt att se aktuell state
- Ingen drift detection

**Varför inte vald:** Mindre säkert än GitOps, svårare att audita

---

### 3. Flux (alternativ GitOps-verktyg)
**Fördelar:**
- Modern GitOps-lösning
- Bra Helm-support
- Lightweight

**Nackdelar:**
- ArgoCD redan uppsatt i kluster
- Mindre visuellt än ArgoCD
- Team inte bekanta med Flux

**Varför inte vald:** ArgoCD redan finns och fungerar

---

## Konsekvenser

### Positiva
- ✅ **Git som single source of truth** - All config i Git
- ✅ **Reproducerbarhet** - Samma deployment varje gång
- ✅ **Audit trail** - Varje ändring spårad i Git
- ✅ **Drift detection** - ArgoCD varnar om manual ändringar
- ✅ **Visuell UI** - ArgoCD UI visar deployment-status
- ✅ **Enkel rollback** - Git revert + ArgoCD sync
- ✅ **Separation of concerns** - CI bygger, ArgoCD deployar
- ✅ **Redan uppsatt** - ArgoCD finns i klustret

### Negativa
- ⚠️ **Mer komplexitet** - En extra komponent att lära
- ⚠️ **Git-dependency** - Git blir kritiskt
- ⚠️ **Learning curve** - Team måste lära ArgoCD
- ⚠️ **Delay** - Liten fördröjning (ArgoCD polling)

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| ArgoCD går ner | Manuell fallback med kubectl |
| Git går ner | Cache i ArgoCD, manuell fallback |
| Fel Helm values | PR reviews, test i dev först |
| Sync-loopar | ArgoCD self-heal kan pausas |

## Tekniska detaljer

### Repository-struktur

**Variant 1: Monorepo (rekommenderat för små team)**
```
snacka-integration/
├── src/                          # Application code
│   ├── MeetingService/
│   ├── WebhookHandler/
│   └── ...
├── helm/                         # Helm charts
│   ├── charts/
│   │   ├── meeting-service/
│   │   │   ├── Chart.yaml
│   │   │   ├── values.yaml       # Defaults
│   │   │   └── templates/
│   │   └── api-gateway/
│   └── values/                   # Environment-specific
│       ├── dev.yaml
│       ├── test.yaml
│       └── prod.yaml
└── argocd/                       # ArgoCD app definitions
    ├── apps/
    │   ├── meeting-service.yaml
    │   └── api-gateway.yaml
    └── projects/
        └── snacka.yaml
```

**Variant 2: Separate repos**
```
Repo 1: snacka-integration-app (kod)
Repo 2: snacka-integration-helm (charts + values)
```

---

### Helm Chart exempel

**Chart.yaml:**
```yaml
apiVersion: v2
name: meeting-service
description: Meeting Service for Snacka Integration
version: 1.0.0
appVersion: "1.0.0"
```

**values.yaml (default):**
```yaml
replicaCount: 2

image:
  repository: registry.yourdomain.se/snacka/meeting-service
  tag: "latest"  # Overridden by CI
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: api.snacka.yourdomain.se
      paths:
        - path: /meetings
          pathType: Prefix

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

env:
  - name: ASPNETCORE_ENVIRONMENT
    value: "Production"
  - name: ConnectionStrings__PostgreSQL
    valueFrom:
      secretKeyRef:
        name: meeting-service-secrets
        key: postgres-connection

livenessProbe:
  httpGet:
    path: /health/live
    port: 80
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health/ready
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
```

**values/prod.yaml (override för produktion):**
```yaml
replicaCount: 3

image:
  tag: "v1.2.3"  # Updated by CI

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10

ingress:
  hosts:
    - host: api.snacka.yourdomain.se
      paths:
        - path: /meetings
          pathType: Prefix
```

---

### ArgoCD Application definition

**argocd/apps/meeting-service.yaml:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: meeting-service-prod
  namespace: argocd
spec:
  project: snacka
  
  source:
    repoURL: https://github.com/yourdomain/snacka-integration
    targetRevision: main
    path: helm/charts/meeting-service
    helm:
      valueFiles:
        - ../../values/prod.yaml
  
  destination:
    server: https://kubernetes.default.svc
    namespace: snacka-prod
  
  syncPolicy:
    automated:
      prune: true      # Ta bort resurser som inte finns i Git
      selfHeal: true   # Återställ manuella ändringar
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  revisionHistoryLimit: 10
```

---

### CI/CD Pipeline (GitHub Actions exempel)

**.github/workflows/deploy.yaml:**
```yaml
name: Build and Update Helm Values

on:
  push:
    branches: [main]
    paths:
      - 'src/MeetingService/**'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Login to Container Registry
        uses: docker/login-action@v2
        with:
          registry: registry.yourdomain.se
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: ./src/MeetingService
          push: true
          tags: |
            registry.yourdomain.se/snacka/meeting-service:${{ github.sha }}
            registry.yourdomain.se/snacka/meeting-service:latest
      
      - name: Update Helm values
        run: |
          # Update image tag in prod values
          sed -i "s|tag: \".*\"|tag: \"${{ github.sha }}\"|" helm/values/prod.yaml
          
          # Commit and push
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add helm/values/prod.yaml
          git commit -m "Update meeting-service to ${{ github.sha }}"
          git push
      
      # ArgoCD detekterar ändringen och deployar automatiskt
```

---

### Deployment-flöde per miljö

#### Utveckling (dev)
```
Git Push → CI Build → Update values/dev.yaml → ArgoCD Sync (auto)
```
- Auto-sync enabled
- Self-heal enabled
- Snabbaste feedback

#### Produktionstest (test)
```
Git Push → CI Build → Update values/test.yaml → ArgoCD Sync (auto)
```
- Auto-sync enabled
- Self-heal enabled
- Validering före produktion

#### Produktion (prod)
```
Git Push → CI Build → Update values/prod.yaml → Manual ArgoCD Sync (initial)
```
**Rekommendation:**
- Auto-sync DISABLED initialt (manuell approve)
- Efter stabilitet: Enable auto-sync med notifications
- Self-heal enabled (återställ drift)

---

### Rollback-strategi

#### Scenario 1: Defekt deploy (inom 5 minuter)
```bash
# Git revert
git revert HEAD
git push

# ArgoCD syncar automatiskt tillbaka
```

#### Scenario 2: Akut rollback
```bash
# Via ArgoCD UI eller CLI
argocd app rollback meeting-service-prod

# Eller git reset
git reset --hard HEAD~1
git push --force
```

#### Scenario 3: Rollback till specifik version
```bash
# Ändra image tag i values/prod.yaml
sed -i 's|tag: "abc123"|tag: "xyz789"|' helm/values/prod.yaml
git commit -am "Rollback to xyz789"
git push
```

---

### Health Checks och Readiness

**Alla services måste implementera:**
- `/health/live` - Liveness probe (är servicen vid liv?)
- `/health/ready` - Readiness probe (är servicen redo att ta requests?)

**Kubernetes använder dessa för:**
- Liveness: Restart container om den failar
- Readiness: Ta bort från load balancer om den failar

**ASP.NET Core implementation:**
```csharp
// Program.cs
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false  // Bara check om app är igång
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});

// Add health checks
builder.Services.AddHealthChecks()
    .AddNpgSql(connectionString, tags: new[] { "ready" })
    .AddRabbitMQ(rabbitConnection, tags: new[] { "ready" });
```

---

### Blue/Green vs Rolling Deployment

**Rolling deployment (default):**
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1        # Max 1 extra pod
    maxUnavailable: 0  # Aldrig mindre än replicaCount
```

**Fördelar:**
- Zero downtime
- Gradvis övergång
- Enklare setup

**Blue/Green (för kritiska deployments):**
- Kräver Argo Rollouts (extra CRD)
- Mer avancerat
- Kan vänta till v2

**Beslut:** Rolling deployment för MVP

---

### Monitoring av deployments

**ArgoCD notifications:**
```yaml
# Skicka Slack-notis vid deployment
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
data:
  service.slack: |
    token: $slack-token
  
  template.app-deployed: |
    message: |
      Application {{.app.metadata.name}} deployed to {{.app.spec.destination.namespace}}
      Version: {{.app.status.sync.revision}}
  
  trigger.on-deployed: |
    - when: app.status.operationState.phase in ['Succeeded']
      send: [app-deployed]
```

**Grafana dashboard:**
- Deployment frequency
- Lead time (commit → deployed)
- MTTR (Mean Time To Recovery)
- Failed deployment rate

---

## Implementationsplan

### Vecka -2: Setup
- [ ] Verifiera ArgoCD access
- [ ] Skapa Git repo-struktur
- [ ] Skapa första Helm chart (Meeting Service)
- [ ] Skapa ArgoCD Application för dev-miljö
- [ ] Test deployment till dev

### Sprint 1: Core services
- [ ] Helm charts för alla microservices
- [ ] ArgoCD Apps för alla services i dev
- [ ] CI pipeline för image builds
- [ ] Automated values updates

### Sprint 2-6: Rollout
- [ ] Deploy till test-miljö
- [ ] Deploy till prod-miljö
- [ ] Monitoring och alerting
- [ ] Dokumentera runbooks

### Sprint 7: Production-ready
- [ ] Load testing
- [ ] Rollback-testing
- [ ] Disaster recovery-plan
- [ ] Team-training

---

## Länkar

- [ArgoCD dokumentation](https://argo-cd.readthedocs.io/)
- [Helm dokumentation](https://helm.sh/docs/)
- [GitOps principles](https://www.gitops.tech/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) (ADR-007)

---

*Senast uppdaterad: 2025-02-11*
