# Arkitekturöversikt

## Systemlandskap

Snacka Integration Project integrerar tre kärnystem:

```
┌─────────────────────────────────────────────────────────────┐
│                    Användare                                 │
└────────────┬────────────────────────────┬───────────────────┘
             │                            │
    ┌────────▼────────┐          ┌───────▼────────┐
    │  Rocket.Chat    │          │    Outlook     │
    │   (Snacka)      │          │   (Client)     │
    └────────┬────────┘          └───────┬────────┘
             │                            │
             │                   ┌────────▼─────────┐
             │                   │  Exchange Server │
             │                   └────────┬─────────┘
             │                            │
             └────────────┬───────────────┘
                          │
             ┌────────────▼────────────┐
             │  Integrationslager      │
             │  (.NET 10 Microservices)│
             └────────────┬────────────┘
                          │
             ┌────────────▼────────────┐
             │    Snacka Meet          │
             │    (Jitsi Meet)         │
             └─────────────────────────┘
```

## Arkitekturprinciper

Följande principer ska styra alla design- och teknikval:

1. **Snacka är navet**  
   All användarinteraktion utgår från Snacka. Övriga system integreras mot Snacka – inte användaren.

2. **Lös koppling mellan system**  
   Integrationer ska vara API-baserade, händelsestyrda och utbytbara.

3. **Identitet först**  
   Gemensam identitet och auktorisation är en förutsättning för övriga integrationer.

4. **Policy före funktion**  
   Centrala regler styr beteende (t.ex. inspelning, externa deltagare).

5. **On-prem-optimerad design**  
   Inga beroenden till externa SaaS-tjänster krävs för kärnflöden.

### Designimplikationer

**Snacka äger möteskontexten:**
- Snacka Meet är en ren medietjänst (video/ljud)
- Mötes-metadata, deltagare och historik lagras i integrationslager
- Kanalen är mötets "hem"

**Exchange är system of record för tid:**
- Kalenderhändelser skapas i Exchange
- Snacka läser kalenderstatus för närvaro
- Ingen dubblering av kalenderlogik

**Integrationslager som orkestrator:**
- Koordinerar mellan Snacka, Jitsi och Exchange
- Utvärderar policies centralt
- Aggregerar närvaro från olika källor
- Loggar alla händelser för spårbarhet

## Integrationslager (rekommenderad modell)

Ett logiskt integrationslager etableras för att minska punkt-till-punkt-kopplingar.

### Funktioner i integrationslagret

- API-anrop mellan system
- Webhooks och events
- Policyutvärdering
- Status- och närvarosammanslagning
- Loggning och spårbarhet

> Integrationslagret kan initialt realiseras som ett fåtal tjänster eller appar, men ska betraktas som en **arkitekturell funktion**, inte en produkt.

---

## System-till-system-relationer

### Snacka ↔ Snacka Meet

**Vad som integreras:**
- Skapa mötesrum
- Starta / avsluta möten
- Deltagarstatus
- Mötesmetadata (ID, ägare, kanal)

**Beslutsimplikation:**  
Snacka äger möteskontexten, Meet är en ren medietjänst.

**Implementation:**
- Rocket.Chat → Integrationslager → Jitsi API
- Jitsi Webhooks → Integrationslager → Rocket.Chat API
- JWT tokens för autentisering

---

### Snacka ↔ Exchange

**Vad som integreras:**
- Läs kalenderstatus för närvaro
- Skapa möteslänkar i kalender
- Skicka notifieringar

**Beslutsimplikation:**  
Exchange är system of record för tid, Snacka för kontext.

**Implementation:**
- Outlook Add-in → Integrationslager
- Integrationslager → Exchange API (EWS eller Graph)
- Polling av kalenderstatus var 5:e minut

---

### Exchange ↔ Snacka Meet

**Beslutsimplikation:**  
Endast indirekt via Snacka eller integrationslager. Undvik direktkoppling för att minska komplexitet.

**Rationale:**
- Ingen direkt kommunikation behövs
- Integrationslager orkesterar allt
- Separation of concerns

---

## Identitet och åtkomst

### Rekommenderad modell
- Gemensam IdP: AD FS (Windows Server 2022)
- OIDC för Rocket.Chat
- JWT tokens för Jitsi Meet
- OAuth 2.0 för Exchange Graph API (om Graph används)

### Attribut som måste delas
- Användar-ID (sub)
- Namn (name)
- E-post (email)
- Roll (groups): standard, mötesägare, admin

**Arkitektbeslut:**  
Inga lokala användarkataloger ska vara auktoritativa. AD FS är single source of truth.

---

## Närvaro och status – arkitektur

### Källor
- **Snacka** (manuell status)
- **Exchange** (kalenderstatus)
- **Snacka Meet** (aktiv session via webhooks)

### Sammanslagning
- Central logik i Presence Service (integrationslager)
- Ett beräknat statusvärde exponeras till Snacka
- Prioritetsordning:
  1. Aktivt möte → "I möte" 🔴
  2. Kalender upptagen → "Upptagen" 🟡
  3. Manuell status → Vad användaren satt 🟢

**Arkitektbeslut:**  
Närvaro är en härledd tjänst, inte en egenskap i ett enskilt system.

---

## Notifieringar och händelser

### Händelsetyper
- Möte skapat
- Möte startat
- Möte avslutat
- Deltagare ansluten
- Deltagare frånkopplad
- Inspelning startad/stoppad

### Konsumenter
- Snacka UI (för notifieringar)
- Logging Service (för spårbarhet)
- Notification Service (för påminnelser)
- Eventuella framtida appar

### Event bus
- RabbitMQ används för event distribution
- Events publiceras av Meeting Processor
- Multiple consumers kan prenumerera

**Arkitektbeslut:**  
Händelser är förstaklassmedborgare i arkitekturen.

---

## Loggning, spårbarhet och support

### Centrala krav
- **Korrelations-ID per möte** (format: `snacka-{timestamp}-{random}`)
- **Koppling mellan:**
  - Användar-ID
  - Mötes-ID
  - Kanal-ID
  - Kalenderhändelse-ID (Exchange)
  - Jitsi room-ID

### Loggning
- Structured logging med Serilog
- Korrelations-ID i alla logs
- Centraliserad i Elasticsearch

### Support-nytta
- Ett mötes-ID räcker för felsökning
- Tydlig kedja mellan system
- Komplett audit trail

**Arkitektbeslut:**  
Loggning designas in från start – inte i efterhand.

## Teknisk stack

### Core
- **.NET 10** - Microservices framework
- **PostgreSQL 16+** - Primär databas
- **Redis 7** - Caching och sessions
- **RabbitMQ 3.12** - Message bus
- **YARP** - API Gateway

### Deployment & Ops
- **OpenShift (Kubernetes)** - Container orchestration
- **ArgoCD** - GitOps continuous deployment
- **Helm Charts** - Application packaging
- **Bitnami SealedSecrets** - Secrets management

### Monitoring & Observability
- **Prometheus** - Metrics collection
- **Grafana** - Dashboards och visualization
- **OpenTelemetry** - Distributed tracing
- **Serilog** - Structured logging
- **Elasticsearch** - Log storage och search
- **Grafana Alerts / AlertManager** - Alerting

### Microservices
```
API Gateway (YARP)
    ↓
┌───────────────┬──────────────┬────────────────┐
│               │              │                │
Meeting Service  Presence      Webhook Handler
(API)            Service       (API)
                 (API)
    ↓                ↓              ↓
┌───────────────┬──────────────┬────────────────┐
│               │              │                │
Meeting          Logging       Notification
Processor        Service       Service
(Worker)         (Worker)      (Worker)
```

### Externa system
- **Rocket.Chat** - REST API v1 + OIDC
- **Jitsi Meet** - REST API + JWT (utan Jibri i MVP)
- **Exchange** - EWS (Exchange Web Services)
- **Outlook** - Office Add-in
- **AD FS** - OIDC Identity Provider

## Dataflöde

### Exempel: Schemalagt möte från Outlook

```mermaid
sequenceDiagram
    actor U as Användare
    participant O as Outlook
    participant I as Integrationslager
    participant IdP as AD FS
    participant SM as Snacka Meet
    participant S as Snacka
    participant E as Exchange

    U->>O: Skapar möte
    U->>O: Klickar "Snacka Meet"
    O->>I: POST /api/meetings
    I->>IdP: Validera token
    IdP-->>I: OK + attribut
    I->>SM: Skapa mötesrum
    SM-->>I: Rum-URL + JWT
    I->>S: Skapa/hitta kanal
    S-->>I: Kanal-URL
    I->>S: Posta mötesinfo
    I->>E: Uppdatera kalender
    E-->>O: Bekräftelse
    O-->>U: Möte klart
```

Se [sequence-outlook-booking.md](diagrams/sequence-outlook-booking.md) för fullständigt flöde.

## Säkerhet

### Autentisering
- **AD FS** som Identity Provider (Windows Server 2022)
- **OpenID Connect (OIDC)** för Rocket.Chat-inloggning
- **JWT tokens** för API-autentisering mellan services
- **OAuth 2.0** för Exchange Graph API (om Graph API används)

### Token-flöde
```
1. Användare loggar in via Rocket.Chat
2. Rocket.Chat → AD FS (OIDC Authorization Code Flow)
3. AD FS → JWT tokens (ID token + Access token)
4. Rocket.Chat validerar ID token, skapar session
5. API-anrop använder Access token (Bearer token)
6. Alla microservices validerar JWT mot AD FS
```

### JWT Claims
```json
{
  "sub": "user-unique-id",
  "email": "user@yourdomain.se",
  "name": "Full Name",
  "preferred_username": "username",
  "groups": ["Snacka-Users", "Meeting-Moderators"],
  "iss": "https://adfs.yourdomain.se",
  "aud": "snacka-api",
  "exp": 1707667200
}
```

### Kommunikation
- **TLS 1.2+** för all kommunikation
- **mTLS** mellan microservices (om möjligt)
- **API Gateway** hanterar all extern trafik och JWT-validering

### Data
- **Kryptering i vila** för PostgreSQL
- **Secrets management** via Kubernetes secrets eller Azure Key Vault
- **PII-hantering** enligt GDPR
- **JWT signing keys** hanteras av AD FS

## Skalning

### Designmål
- **5000 möten/dag** = ~208 möten/timme = ~3.5 möten/minut
- **Samtidiga möten vid peak:** ~2500
- **API response time:** <2s vid 95:e percentilen
- **Uptime:** 99.9%

### Skalningsstrategi
```yaml
Services:
  API Gateway: 2 replicas (kan skalas till 5)
  Meeting Service: 3 replicas (kan skalas till 10)
  Meeting Processor: 5 replicas (event-driven scaling)
  Presence Service: 2 replicas
  Webhook Handler: 3 replicas

Database:
  PostgreSQL: Primary + read replica (vid behov)
  Connection pooling: 100 connections/service
  
Cache:
  Redis: Single instance (kan klustras vid behov)
  
Message Bus:
  RabbitMQ: Single instance (kan klustras vid behov)
```

## Deployment

### Miljöer
```
Development  → OpenShift (Kubernetes)
Test         → OpenShift (Kubernetes)  
Production   → OpenShift (Kubernetes)
```

### CI/CD & GitOps
```
Git Push (code)
    ↓
GitHub Actions (build & test)
    ↓
Build Docker Images
    ↓
Push to Container Registry
    ↓
Update Helm Charts in Git
    ↓
ArgoCD (kontinuerlig synk)
    ↓
Deploy to OpenShift
    ↓
Health Checks & Smoke Tests
```

**GitOps Workflow:**
- **Source:** Helm charts + values-filer i Git
- **Sync:** ArgoCD läser från Git
- **Deploy:** ArgoCD provisionerar till OpenShift
- **Secrets:** SealedSecrets (krypterade i Git)

**Per miljö:**
- Separata values-filer: `values-dev.yaml`, `values-test.yaml`, `values-prod.yaml`
- ArgoCD applications per miljö
- Automatisk deployment till dev, manuell till prod

## Deployment

> **Status:** ✅ Alla beslut fattade, kluster tillgängliga

### Plattform
- **Kubernetes (OpenShift)** - Finns för dev, test, prod
- **GitOps:** ArgoCD
- **Packaging:** Helm charts
- **Configuration:** Values-filer per miljö

### Miljöer
```
Utveckling (dev):
- Kubernetes kluster tillgängligt
- Auto-sync enabled
- Snabb iteration

Produktionstest (test):
- Kubernetes kluster tillgängligt
- Auto-sync enabled
- Validering före produktion

Produktion (prod):
- Kubernetes kluster tillgängligt
- Manual sync (initial), auto-sync efter stabilitet
- Full monitoring och alerting
```

### CI/CD Pipeline
```
Git Push → GitHub Actions
    ↓
Build .NET Services
    ↓
Run Tests (Unit + Integration)
    ↓
Build Docker Images
    ↓
Push to Registry
    ↓
Update Helm Values
    ↓
ArgoCD Detects Change
    ↓
Deploy to Environment
    ↓
Smoke Tests
```

### Secrets Management
- **Bitnami Sealed Secrets**
- Krypterade secrets i Git
- Kubeseal CLI för developers
- Automatic decryption i cluster

Se [ADR-006](decisions/006-gitops-argocd.md) och [ADR-007](decisions/007-sealed-secrets.md) för detaljer.

---

## Monitoring & Observability

> **Status:** ✅ Stack redan uppsatt i Kubernetes-kluster

### Metrics
- **Prometheus** - Metric collection från alla microservices
- **Grafana** - Dashboards och visualisering
- Exporters för .NET (prometheus-net library)
- Standard metrics: CPU, minne, request rate, errors

### Tracing
- **OpenTelemetry** - Distributed tracing
- .NET integration via OpenTelemetry .NET SDK
- Trace context propagation mellan services
- Jaeger eller Zipkin som backend (beroende på kluster-setup)

### Logging
- **Serilog** - Structured logging i .NET
- **Elasticsearch** - Centraliserad log-storage
- **Kibana** - Log-sökning och visualisering
- Correlation ID i alla logs

### Alerting
- **Grafana Alerts** eller **AlertManager**
- Alert vid:
  - API response time >2s (P95)
  - Error rate >1%
  - Pod restarts
  - Database connection failures
- Notifications: **Slack** + Email

## Arkitekturbeslut (ADR)

Se [decisions/](decisions/) för alla Architecture Decision Records.

**Fattade och dokumenterade beslut:**
- [ADR-001: Use .NET Microservices](decisions/001-use-dotnet-microservices.md) ✅
- [ADR-002: Use PostgreSQL](decisions/002-use-postgresql.md) ✅
- [ADR-003: Use OIDC with AD FS](decisions/003-use-adfs-oidc.md) ✅
- [ADR-004: Use RabbitMQ for Messaging](decisions/004-use-rabbitmq.md) ✅ **NY!**
- [ADR-005: Use YARP as API Gateway](decisions/005-use-yarp.md) ✅ **NY!**
- [ADR-006: Kubernetes Deployment with GitOps](decisions/006-use-kubernetes-gitops.md) ✅ **NY!**

**Alla kritiska arkitekturbeslut är fattade och dokumenterade!** 🎉  
Se [decisions-status.md](decisions-status.md) för komplett översikt.

## Framtida arkitektur (v2+)

Möjliga förbättringar:
- **Service mesh** (Istio/Linkerd) för mer avancerad traffic management
- **Event sourcing** för full auditability
- **CQRS** för separerade read/write models
- **GraphQL** API för frontend
- **gRPC** mellan interna services för bättre performance

---

*Senast uppdaterad: 2025-02-11*
