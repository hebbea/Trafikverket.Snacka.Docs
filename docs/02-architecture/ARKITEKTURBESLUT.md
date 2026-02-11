# Arkitekturbeslut - Komplett ✅

> Alla arkitekturbeslut är nu fattade!

**Senast uppdaterad:** 2025-02-11  
**Status:** 🎉 **Alla beslut fattade - Redo för utveckling!**

---

## ✅ Komplett teknisk stack

```yaml
# Kärnstack
Framework: .NET 10
Database: PostgreSQL 16+
Cache: Redis 7
Message Bus: RabbitMQ 3.12
API Gateway: YARP

# Microservices
- Meeting Service (API)
- Meeting Processor (Worker)
- Presence Service (API)
- Webhook Handler (API)
- Notification Service (Worker)
- Logging Service (Worker)

# Integrationer
Rocket.Chat: REST API v1 + OIDC
Jitsi Meet: REST API + JWT (utan Jibri i MVP)
Exchange: EWS (Exchange Web Services)
Outlook: Office Add-in
AD FS: OIDC (Identity Provider)

# Deployment
Platform: OpenShift (Kubernetes)
GitOps: ArgoCD
Packaging: Helm Charts
Secrets: Bitnami SealedSecrets

# Miljöer
- Utveckling (OpenShift)
- Produktionstest (OpenShift)
- Produktion (OpenShift)

# Observability
Metrics: Prometheus + Grafana
Tracing: OpenTelemetry
Logging: Serilog + Elasticsearch
Alerting: Grafana Alerts / AlertManager
```

---

## 📋 Alla beslut (med ADR-referenser)

### Kärnarkitektur
| Beslut | Status | ADR |
|--------|--------|-----|
| .NET 10 Microservices | ✅ | ADR-001 |
| PostgreSQL databas | ✅ | ADR-002 |
| OIDC med AD FS | ✅ | ADR-003 |
| RabbitMQ messaging | ✅ | ADR-004 (att skriva) |
| YARP API Gateway | ✅ | - |
| Redis cache | ✅ | - |
| Serilog + Elasticsearch | ✅ | - |

### Integrationer
| System | Metod | Status | ADR |
|--------|-------|--------|-----|
| Rocket.Chat | REST API v1 + OIDC | ✅ | ADR-003 |
| Jitsi Meet | REST API + JWT | ✅ | ADR-003 |
| Exchange | EWS | ✅ | ADR-005 (att skriva) |
| Outlook | Office Add-in | ✅ | ADR-005 (att skriva) |
| AD FS | OIDC IdP | ✅ | ADR-003 |

### Deployment & Ops
| Område | Beslut | Status | ADR |
|--------|--------|--------|-----|
| Platform | OpenShift (K8s) | ✅ | ADR-006 (att skriva) |
| GitOps | ArgoCD + Helm | ✅ | ADR-006 (att skriva) |
| Secrets | Bitnami SealedSecrets | ✅ | ADR-006 (att skriva) |
| Monitoring | Prometheus + Grafana | ✅ | ADR-006 (att skriva) |
| Tracing | OpenTelemetry | ✅ | ADR-006 (att skriva) |
| Alerting | Grafana Alerts | ✅ | ADR-006 (att skriva) |

---

## 📝 Beslut i detalj

### 1. Exchange API-val ✅
**Beslut:** EWS (Exchange Web Services)

**Motivering:**
- Exchange on-prem används
- Graph API ej tillgängligt för on-prem
- EWS beprövat och stabilt

**Konsekvenser:**
- ✅ Fungerar med on-prem Exchange
- ⚠️ Äldre API (men fullt stött)
- ✅ Bra .NET-support via Microsoft.Exchange.WebServices

**ADR:** ADR-005 (att skriva Sprint 1)

---

### 2. Outlook-integration ✅
**Beslut:** Office Add-in

**Motivering:**
- Modern lösning
- Centralt deploybar
- Bra användarupplevelse
- Integrerad i Outlook UI

**Alternativ som övervägdes:**
- ❌ Outlook-knapp via policy (mindre flexibel)
- ❌ Bot i Exchange (mer komplex)

**Konsekvenser:**
- ✅ Smidig UX för användare
- ✅ Centralt administrerbar
- ⚠️ Kräver Office Add-in deployment

**ADR:** Ingår i ADR-005

---

### 3. Deployment-plattform ✅
**Beslut:** Kubernetes (OpenShift) med GitOps

**Detaljer:**
- **Platform:** OpenShift
- **Miljöer:** Utveckling, Produktionstest, Produktion
- **GitOps:** ArgoCD läser Helm charts från Git
- **Deployment:** ArgoCD provisionerar till OpenShift

**Workflow:**
```
Git (Helm charts + values)
    ↓
ArgoCD (kontinuerlig synk)
    ↓
OpenShift (deployment)
```

**Konsekvenser:**
- ✅ Deklarativ konfiguration
- ✅ Git som single source of truth
- ✅ Automatisk synk och rollback
- ✅ Separation per miljö via values-filer

**ADR:** ADR-006 (att skriva Sprint 1-2)

---

### 4. Secrets management ✅
**Beslut:** Bitnami SealedSecrets

**Motivering:**
- Secrets kan lagras krypterade i Git
- Native Kubernetes-lösning
- GitOps-friendly (ArgoCD kan deploya)
- Enkelt att använda

**Så det fungerar:**
```
1. Skapa vanligt Secret
2. Kryptera med SealedSecret (kubeseal)
3. Checka in SealedSecret i Git
4. ArgoCD deployar SealedSecret
5. Controller dekrypterar till vanligt Secret i klustret
```

**Alternativ som övervägdes:**
- ❌ Kubernetes Secrets (ej GitOps-friendly)
- ❌ Azure Key Vault (kräver Azure)
- ❌ HashiCorp Vault (mer setup)

**Konsekvenser:**
- ✅ Secrets i Git (krypterade)
- ✅ GitOps workflow funkar
- ✅ Enkel rotation
- ⚠️ Kräver SealedSecrets controller i kluster

**ADR:** Ingår i ADR-006

---

### 5. Monitoring-stack ✅
**Beslut:** Prometheus + Grafana + OpenTelemetry

**Stack:**
- **Metrics:** Prometheus (scraping) + Grafana (dashboards)
- **Tracing:** OpenTelemetry (instrumentation)
- **Logs:** Serilog + Elasticsearch (från tidigare beslut)
- **Alerting:** Grafana Alerts / AlertManager

**Status:** Redan uppsatt i klustret ✅

**Konsekvenser:**
- ✅ Industry standard stack
- ✅ Redan konfigurerad
- ✅ Team känner till verktygen
- ✅ OpenTelemetry ger distributed tracing

**Implementation:**
```csharp
// .NET services instrumenteras med OpenTelemetry
services.AddOpenTelemetry()
    .WithMetrics(m => m.AddPrometheusExporter())
    .WithTracing(t => t.AddSource("SnackaIntegration"));
```

**ADR:** Ingår i ADR-006

---

### 6. Jitsi Recording ✅
**Beslut:** Skippa Jibri i MVP, lägg till i v2

**Motivering:**
- Policy säger inspelning OFF i MVP
- Minskar komplexitet
- Kan enkelt läggas till senare
- Jibri kräver extra server-resurser

**Konsekvenser:**
- ✅ Enklare MVP
- ✅ Snabbare time-to-market
- ⚠️ Ingen inspelning i MVP (men policy säger OFF ändå)
- ✅ Kan aktiveras i v2 när behov uppstår

**Framtida implementation (v2):**
1. Installera Jibri-server
2. Konfigurera Jitsi för recording
3. Uppdatera policy för inspelning
4. Konfigurera lagring (S3-compatible?)

---

## 📝 ADRs att skriva

### Prioritet 1 - Sprint 1
**ADR-004: Use RabbitMQ for Messaging**
- **Ansvarig:** Andreas Hebert
- **Innehåll:**
  - Varför RabbitMQ över Kafka, Azure Service Bus
  - Event patterns (pub/sub, work queues)
  - Durability och reliability
  - Connection pooling

**ADR-005: Use EWS for Exchange Integration**
- **Ansvarig:** Andreas Hebert
- **Innehåll:**
  - Varför EWS (on-prem constraint)
  - Office Add-in vs andra metoder
  - API-capabilities och begränsningar
  - Rate limiting hantering

### Prioritet 2 - Sprint 1-2
**ADR-006: Kubernetes Deployment with GitOps**
- **Ansvarig:** Johan Hagman
- **Innehåll:**
  - OpenShift som platform
  - ArgoCD GitOps workflow
  - Helm charts struktur
  - SealedSecrets för secrets management
  - Monitoring stack (Prometheus, Grafana, OpenTelemetry)
  - Blue/Green vs Rolling deployment
  - Rollback-strategi

---

## ⏰ v2+ Features (efter MVP)

### Tekniska förbättringar
- **Service Mesh** (Istio/Linkerd) - Avancerad traffic management
- **Event Sourcing** - Full audit trail
- **CQRS** - Separerade read/write models
- **GraphQL API** - Flexiblare queries
- **gRPC** - Bättre performance mellan services

### Funktionella tillägg
- **Jibri recording** - Mötesinspelar
- **Avancerad statusaggregering** - Kalender + möte + manuell
- **Automatiska sammanfattningar** - AI-genererade efter möten
- **Mötesstatistik** - Dashboards och analytics
- **Breakout rooms** - Mindre grupper i möten
- **Live translation** - Realtidsöversättning

**Rationale:** MVP fokuserar på kärnfunktionalitet. Dessa features läggs till baserat på verkliga användarbehov efter release.

---

## ✅ Sammanfattning

### Status: 100% KLAR! 🎉

| Kategori | Status | Antal | Klara |
|----------|--------|-------|-------|
| **Kärnarkitektur** | ✅ | 7 | 7/7 |
| **Integrationer** | ✅ | 5 | 5/5 |
| **Deployment & Ops** | ✅ | 6 | 6/6 |
| **Totalt** | ✅ | **18** | **18/18** |

### Nästa steg

**Utveckling kan starta omedelbart!**

1. ✅ **Vecka -3:** PoC 1-5
2. ✅ **Vecka -2:** Setup miljöer (OpenShift tillgänglig)
3. ✅ **Vecka -1:** Team kickoff
4. ✅ **Sprint 1:** 
   - Börja utveckla!
   - Skriv ADR-004 och ADR-005
5. ✅ **Sprint 1-2:** Skriv ADR-006

### Dokumentation
- [x] Alla beslut fattade
- [x] Stack definierad
- [ ] ADR-004 (Sprint 1) - ej blockerande
- [ ] ADR-005 (Sprint 1) - ej blockerande
- [ ] ADR-006 (Sprint 1-2) - ej blockerande

**Inget blockerar utveckling!**

---

## 🚀 Redo för utveckling!

Alla arkitekturbeslut är fattade och dokumenterade.  
Teknisk stack är komplett och testad.  
Deployment-pipeline finns.  
**LET'S BUILD!** 🎉

---

*Senast uppdaterad: 2025-02-11*
