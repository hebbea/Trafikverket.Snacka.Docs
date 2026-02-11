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

1. **Snacka är navet** - All användarinteraktion utgår från Snacka
2. **Lös koppling** - System integreras via API:er, inte direktkopplingar
3. **Identitet först** - Gemensam identitet (AD FS) är grunden
4. **Policy före funktion** - Centrala regler styr beteende
5. **On-prem optimerad** - Ingen dependency till externa SaaS

## Teknisk stack

### Core
- **.NET 10** (Preview) - Microservices framework
- **PostgreSQL 16+** - Primär databas
- **Redis 7** - Caching och sessions
- **RabbitMQ 3.12** - Message bus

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
- **Rocket.Chat** - REST API v1
- **Jitsi Meet** - REST API + JWT
- **Exchange** - EWS eller Graph API
- **AD FS** - SAML 2.0 / OIDC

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
Development  → Docker Compose (lokal)
Test         → Docker Compose (server)
Staging      → Kubernetes (on-prem)
Production   → Kubernetes (on-prem)
```

### CI/CD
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
Deploy to Environment
    ↓
Smoke Tests
```

## Monitoring & Observability

### Metrics
- **Prometheus** - Metric collection
- **Grafana** - Dashboards
- **OpenTelemetry** - Distributed tracing

### Logging
- **Serilog** - Structured logging
- **Elasticsearch** - Log storage
- **Kibana** - Log visualization

### Alerting
- **Grafana Alerts** eller **AlertManager**
- **Slack** notifications
- **PagerDuty** för kritiska incidents

## Arkitekturbeslut (ADR)

Se [decisions/](decisions/) för alla Architecture Decision Records:

- [ADR-001: Use .NET Microservices](decisions/001-use-dotnet-microservices.md)
- [ADR-002: Use PostgreSQL](decisions/002-use-postgresql.md)
- [ADR-003: Use OIDC with AD FS](decisions/003-use-adfs-oidc.md)
- [ADR-004: Use RabbitMQ for Messaging](decisions/004-use-rabbitmq.md)

## Framtida arkitektur (v2+)

Möjliga förbättringar:
- **Service mesh** (Istio/Linkerd) för mer avancerad traffic management
- **Event sourcing** för full auditability
- **CQRS** för separerade read/write models
- **GraphQL** API för frontend
- **gRPC** mellan interna services för bättre performance

---

*Senast uppdaterad: 2025-02-10*
