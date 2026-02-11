# ADR-006: Kubernetes Deployment with GitOps

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, Andreas Hebert, teamet  
**Teknisk lead:** Johan Hagman (DevOps Lead)

## Kontext och problem

Vi behöver en deployment-strategi som:
- Stödjer flera miljöer (dev, test, prod)
- Är reproducerbar och versionshanterad
- Minimerar manuella steg
- Stödjer snabb rollback
- Ger god överblick över vad som är deployd

Tekniska krav:
- On-prem hosting
- Microservices-arkitektur (6+ services)
- Secrets management
- Configuration per miljö

## Beslut

Vi väljer **Kubernetes (OpenShift) med GitOps** som deployment-plattform:
- **Orkestreringsplattform:** Kubernetes/OpenShift
- **GitOps-verktyg:** ArgoCD
- **Paketformat:** Helm charts
- **Konfiguration:** Values-filer per miljö
- **Secrets:** Bitnami SealedSecrets

## Alternativ som övervägdes

### 1. Docker Compose på VM:er
**Fördelar:**
- Enkelt att sätta upp
- Mindre operational overhead
- Lättare för mindre team

**Nackdelar:**
- Manuell skalning
- Ingen self-healing
- Svårare att hantera multi-service deployments
- Manuell rolling updates

**Varför inte vald:** Inte skalbart, saknar automation

### 2. Kubernetes utan GitOps
**Fördelar:**
- Flexibelt
- Direkta kubectl apply

**Nackdelar:**
- Svårare att spåra vad som är deployd
- Manuella deployments
- Configuration drift mellan miljöer
- Ingen audit trail

**Varför inte vald:** Saknar automation och spårbarhet

### 3. Azure Kubernetes Service (AKS)
**Fördelar:**
- Managed Kubernetes
- Bra integration med Azure
- Mindre operational overhead

**Nackdelar:**
- Kräver Azure (vi kör on-prem)
- Kostnad
- Vendor lock-in

**Varför inte vald:** On-prem constraint

## Konsekvenser

### Positiva
- ✅ Kubernetes kluster finns redan för dev, test, prod
- ✅ GitOps ger full audit trail (allt i Git)
- ✅ Deklarativ konfiguration (desired state)
- ✅ Automatisk sync från Git
- ✅ Enkel rollback (revert Git commit)
- ✅ Self-healing (pods startar om automatiskt)
- ✅ Horisontell skalning (HPA)
- ✅ SealedSecrets löser secrets-management i GitOps
- ✅ Helm charts återanvändbara mellan miljöer

### Negativa
- ⚠️ Operational complexity (Kubernetes)
- ⚠️ Inlärningskurva för teamet
- ⚠️ ArgoCD måste konfigureras och underhållas
- ⚠️ Debugging mer komplext än enkel VM

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| Team saknar Kubernetes-kunskap | Utbildning, dokumentation, runbooks |
| ArgoCD konfigurationsfel | Testa i dev först, gradvis rollout |
| Secrets läckage i Git | SealedSecrets (krypterade), aldrig plain secrets |
| Deployment failures | Health checks, rollback-strategi |

## Tekniska detaljer

### Arkitektur

```
┌────────────────────────────────────────────┐
│              Git Repository                │
│  ┌──────────────────────────────────────┐  │
│  │ helm-charts/                         │  │
│  │   ├── api-gateway/                   │  │
│  │   ├── meeting-service/               │  │
│  │   ├── presence-service/              │  │
│  │   └── ...                            │  │
│  │                                      │  │
│  │ environments/                        │  │
│  │   ├── dev/                           │  │
│  │   │   ├── values-api-gateway.yaml   │  │
│  │   │   └── sealed-secrets.yaml       │  │
│  │   ├── test/                          │  │
│  │   └── prod/                          │  │
│  └──────────────────────────────────────┘  │
└────────────┬───────────────────────────────┘
             │ Git Push
             ▼
┌────────────────────────────────────────────┐
│            ArgoCD                          │
│  ┌──────────────────────────────────────┐  │
│  │ Application Controller               │  │
│  │  - Monitors Git repo                 │  │
│  │  - Syncs to cluster                  │  │
│  │  - Reports sync status               │  │
│  └──────────────────────────────────────┘  │
└────────────┬───────────────────────────────┘
             │ kubectl apply
             ▼
┌────────────────────────────────────────────┐
│      OpenShift Kubernetes Cluster         │
│  ┌──────────────────────────────────────┐  │
│  │ Namespaces:                          │  │
│  │  - snacka-dev                        │  │
│  │  - snacka-test                       │  │
│  │  - snacka-prod                       │  │
│  │                                      │  │
│  │ Per namespace:                       │  │
│  │  - Deployments (microservices)       │  │
│  │  - Services                          │  │
│  │  - Ingress/Routes                    │  │
│  │  - ConfigMaps                        │  │
│  │  - SealedSecrets → Secrets           │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

### Helm Chart struktur

```
helm-charts/
├── meeting-service/
│   ├── Chart.yaml
│   ├── values.yaml              # Default values
│   ├── templates/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   ├── configmap.yaml
│   │   └── hpa.yaml             # Horizontal Pod Autoscaler
│   └── README.md
├── api-gateway/
│   └── ...
└── ...
```

**Example Deployment template:**
```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "meeting-service.fullname" . }}
  labels:
    {{- include "meeting-service.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "meeting-service.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "meeting-service.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: meeting-service
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        ports:
        - containerPort: 8080
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: {{ .Values.environment }}
        - name: ConnectionStrings__PostgreSQL
          valueFrom:
            secretKeyRef:
              name: meeting-service-secrets
              key: postgres-connection-string
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        resources:
          requests:
            memory: "256Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### Values per miljö

**environments/dev/values-meeting-service.yaml:**
```yaml
replicaCount: 1
image:
  repository: snacka/meeting-service
  tag: "dev-latest"
environment: Development
resources:
  requests:
    memory: "256Mi"
    cpu: "200m"
  limits:
    memory: "512Mi"
    cpu: "500m"
ingress:
  enabled: true
  host: meeting-api-dev.snacka.local
```

**environments/prod/values-meeting-service.yaml:**
```yaml
replicaCount: 3
image:
  repository: snacka/meeting-service
  tag: "v1.0.5"  # Specific version
environment: Production
resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
ingress:
  enabled: true
  host: meeting-api.snacka.trafikverket.se
```

### ArgoCD Application

**argocd/applications/meeting-service-dev.yaml:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: meeting-service-dev
  namespace: argocd
spec:
  project: snacka
  source:
    repoURL: https://git.yourdomain.se/snacka/helm-charts.git
    targetRevision: main
    path: helm-charts/meeting-service
    helm:
      valueFiles:
      - ../../environments/dev/values-meeting-service.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: snacka-dev
  syncPolicy:
    automated:
      prune: true        # Delete resources not in Git
      selfHeal: true     # Sync if cluster drift detected
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
  revisionHistoryLimit: 10
```

### SealedSecrets

**Kryptera secrets:**
```bash
# Install kubeseal CLI
brew install kubeseal

# Create secret locally (NEVER commit this)
kubectl create secret generic meeting-service-secrets \
  --from-literal=postgres-connection-string="Host=postgres;Database=snacka;..." \
  --dry-run=client -o yaml > secret.yaml

# Seal (encrypt) the secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# Commit sealed-secret.yaml to Git (safe!)
git add environments/dev/sealed-secret.yaml
git commit -m "Add sealed secret for meeting service"
```

**environments/dev/sealed-secret.yaml:**
```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: meeting-service-secrets
  namespace: snacka-dev
spec:
  encryptedData:
    postgres-connection-string: AgBy3i4OJSWK+P...  # Encrypted
  template:
    metadata:
      name: meeting-service-secrets
```

**SealedSecret Controller** (körs i cluster):
- Dekrypterar SealedSecrets
- Skapar vanliga Kubernetes Secrets
- Bara controller har private key

### Deployment Workflow

**1. Developer commits code:**
```bash
git commit -m "feat: Add meeting creation endpoint"
git push origin feature/meeting-creation
```

**2. CI builds and pushes image:**
```yaml
# GitHub Actions
- name: Build and push Docker image
  run: |
    docker build -t snacka/meeting-service:${{ github.sha }} .
    docker push snacka/meeting-service:${{ github.sha }}
```

**3. Update Helm values:**
```bash
# Update image tag in values file
cd environments/dev
sed -i 's/tag: ".*"/tag: "'$GITHUB_SHA'"/' values-meeting-service.yaml
git commit -m "deploy: Update meeting-service to $GITHUB_SHA"
git push
```

**4. ArgoCD syncs automatically:**
- Detects Git change
- Applies new Helm values
- Kubernetes performs rolling update
- Old pods terminate gracefully
- New pods start and pass health checks

**5. Verify deployment:**
```bash
# Check ArgoCD UI or:
argocd app get meeting-service-dev

# Check pods
kubectl get pods -n snacka-dev -l app=meeting-service
```

### Rollback Strategy

**Git-based rollback:**
```bash
# Find previous working commit
git log --oneline environments/prod/values-meeting-service.yaml

# Revert to previous version
git revert HEAD
git push

# ArgoCD auto-syncs to previous state
```

**Manual rollback (emergency):**
```bash
# ArgoCD rollback to previous revision
argocd app rollback meeting-service-prod 5

# Or kubectl rollback
kubectl rollout undo deployment/meeting-service -n snacka-prod
```

### Health Checks

**Liveness probe:**
- Checks if container is alive
- Restarts container if failing

**Readiness probe:**
- Checks if container can receive traffic
- Removes from Service endpoints if failing

**Startup probe:**
- Used for slow-starting apps
- Delays liveness/readiness checks

```csharp
// ASP.NET Core
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});
```

### Resource Limits

**requests:** Guaranteed resources  
**limits:** Maximum allowed

```yaml
resources:
  requests:
    memory: "256Mi"  # Guaranteed
    cpu: "200m"      # 0.2 CPU cores
  limits:
    memory: "512Mi"  # Kill if exceeded
    cpu: "500m"      # Throttle if exceeded
```

**Best practice:**
- Set requests = typical usage
- Set limits = 2x requests (burst capacity)

### Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: meeting-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: meeting-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

## Monitoring & Observability

### Metrics
- Prometheus scrapes pod metrics
- Grafana visualiserar
- AlertManager för notifieringar

### Logs
- Centraliserade med Elasticsearch/Fluentd
- Structured logging med correlation IDs

### Tracing
- OpenTelemetry instrumentation
- Traces visualiseras i Grafana

## Security

**Best practices:**
- Run as non-root user
- Read-only filesystem (där möjligt)
- Drop all capabilities
- NetworkPolicies för begränsa trafik
- Pod Security Standards (restricted)

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
  readOnlyRootFilesystem: true
  capabilities:
    drop:
    - ALL
```

## Disaster Recovery

**Backup:**
- Velero för cluster backups
- PostgreSQL backups (separat)
- Git har all konfiguration

**Recovery:**
1. Restore cluster från Velero
2. ArgoCD syncs från Git
3. Restore PostgreSQL
4. Verify services

## Performance

**Cluster capacity (för 5000 möten/dag):**
- 6 microservices × 2 replicas = 12 pods
- 256MB RAM per pod = ~3GB total
- 0.2 CPU per pod = ~2.4 CPU cores total

**Verdict:** Minimal resource usage, plenty of headroom

## Länkar

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Helm Documentation](https://helm.sh/docs/)
- [SealedSecrets](https://github.com/bitnami-labs/sealed-secrets)

---

*Senast uppdaterad: 2025-02-11*
