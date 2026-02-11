# Kvarstående arkitekturbeslut

> Översikt över beslut som behöver fattas innan utveckling startar

**Senast uppdaterad:** 2025-02-11  
**Status:** 🟡 Analys pågår

---

## ✅ Beslut som redan är fattade

### ADR-001: Microservices-arkitektur (.NET 10)
- **Status:** ✅ Beslutat
- **Motivering:** Teamets .NET-kompetens, skalbarhet, native Exchange-integration
- **Alternativ:** Node.js, monolith, low-code

### ADR-002: PostgreSQL som databas
- **Status:** ✅ Beslutat
- **Motivering:** Gratis, JSONB-support, ACID, bra .NET-support
- **Alternativ:** SQL Server, MySQL, MongoDB

### ADR-003: OIDC med AD FS för autentisering
- **Status:** ✅ Beslutat
- **Motivering:** Modern, JSON-baserad, native JWT, Windows Server 2022-support
- **Alternativ:** SAML 2.0

---

## 🟡 Beslut som BEHÖVER fattas (Kritiska)

### 1. Message Bus / Event System

**Status:** 🔴 Kritiskt - måste beslutas före Sprint 1

**Förslag:** RabbitMQ 3.12
- Nämns i overview.md men ingen formell ADR
- Alternativ: Azure Service Bus, Kafka, Redis Pub/Sub

**Behöver besluta:**
- [ ] Val av message bus-teknologi
- [ ] Deployment-strategi (single instance, clustered)
- [ ] Retention policy för messages
- [ ] Dead letter queue-hantering

**Rekommendation:** Skapa ADR-004: Use RabbitMQ for Event Distribution

**Påverkar:**
- Meeting Processor (konsumerar events)
- Notification Service (konsumerar events)
- Alla services som publicerar events

---

### 2. API Gateway

**Status:** 🟡 Viktigt - bör beslutas före Sprint 2

**Förslag:** YARP (Yet Another Reverse Proxy)
- Nämns i overview.md men ingen formell ADR
- Alternativ: Ocelot, Kong, nginx, Traefik

**Behöver besluta:**
- [ ] Val av API Gateway
- [ ] Rate limiting-strategi
- [ ] Authentication/Authorization på gateway-nivå
- [ ] Routing rules och load balancing

**Rekommendation:** Skapa ADR-005: Use YARP as API Gateway

**Påverkar:**
- Alla externa API-calls
- Load balancing mellan service-instanser
- Security (centraliserad auth-check)

---

### 3. Secrets Management

**Status:** 🟡 Viktigt - måste beslutas före deployment

**Förslag:** Kubernetes Secrets
- Nämns i overview.md men ingen formell ADR
- Alternativ: Azure Key Vault, HashiCorp Vault, Docker Secrets

**Behöver besluta:**
- [ ] Val av secrets management-lösning
- [ ] Rotation-strategi (hur ofta roteras API keys)
- [ ] Backup av secrets
- [ ] Access control (vem/vad får läsa secrets)

**Rekommendation:** Skapa ADR-006: Use Kubernetes Secrets for Secrets Management

**Påverkar:**
- Exchange API credentials
- Rocket.Chat API tokens
- JWT signing keys
- Database passwords

---

### 4. Container Orchestration

**Status:** 🟡 Viktigt - måste beslutas före Sprint 7 (prod deployment)

**Förslag:** Kubernetes (on-prem)
- Nämns i overview.md men ingen formell ADR
- Alternativ: Docker Swarm, OpenShift, Nomad

**Behöver besluta:**
- [ ] Val av orchestration platform
- [ ] Cluster size (antal nodes)
- [ ] High availability-strategi
- [ ] Ingress controller (nginx, Traefik)

**Rekommendation:** Skapa ADR-007: Use Kubernetes for Container Orchestration

**Påverkar:**
- Deployment-strategi
- Scaling (horizontal/vertical)
- Service discovery
- Health checks och self-healing

---

### 5. Monitoring & Observability Stack

**Status:** 🟡 Viktigt - bör beslutas före Sprint 3

**Förslag:** Prometheus + Grafana + OpenTelemetry
- Nämns i overview.md men ingen formell ADR
- Alternativ: ELK stack, Datadog, New Relic, Application Insights

**Behöver besluta:**
- [ ] Val av monitoring-lösning
- [ ] Metrics som ska samlas in
- [ ] Alert-regler och thresholds
- [ ] Retention policy för metrics

**Rekommendation:** Skapa ADR-008: Use Prometheus + Grafana for Monitoring

**Påverkar:**
- Operations (hur man ser systemhälsa)
- Troubleshooting (distributed tracing)
- Capacity planning
- SLA monitoring

---

## 🟢 Beslut som KAN vänta (Icke-kritiska)

### 6. Outlook Integration Approach

**Status:** 🟢 Kan beslutas under Sprint 5

**Förslag:** Office Add-in (manifest-baserad)
- Nämns i sequence-diagrams.md men ingen formell ADR
- Alternativ: COM Add-in, Exchange Event Sink, Power Automate

**Behöver besluta:**
- [ ] Add-in typ (manifest vs COM)
- [ ] Deployment-metod (centrally deployed vs user-installed)
- [ ] Browser-stöd (web, desktop, mobile)

**Påverkar:**
- User experience vid mötesbokande
- Deployment-komplexitet
- Maintenance

---

### 7. Redis för Caching

**Status:** 🟢 Kan beslutas under Sprint 2

**Förslag:** Redis 7
- Nämns i overview.md men ingen formell ADR
- Alternativ: Memcached, in-memory cache (.NET), Hazelcast

**Behöver besluta:**
- [ ] Val av cache-teknologi
- [ ] Cache invalidation-strategi
- [ ] TTL för olika data-typer
- [ ] Persistence (RDB, AOF, none)

**Påverkar:**
- Performance (Exchange API rate limiting)
- Presence Service (snabbare status-lookup)
- Session management

---

### 8. Logging Infrastructure

**Status:** 🟢 Kan beslutas under Sprint 3

**Förslag:** Serilog + Elasticsearch + Kibana
- Nämns i overview.md men ingen formell ADR
- Alternativ: Splunk, Azure Monitor, Grafana Loki

**Behöver besluta:**
- [ ] Val av logging-stack
- [ ] Log retention (hur länge sparas logs)
- [ ] Index strategy (daily, weekly)
- [ ] Alert rules baserat på logs

**Påverkar:**
- Troubleshooting (söka i logs)
- Compliance (retention för audit logs)
- Disk space

---

### 9. Backup & Disaster Recovery

**Status:** 🟢 Kan beslutas före Sprint 7

**Förslag:** TBD
- Inte nämnt i arkitekturen ännu

**Behöver besluta:**
- [ ] Backup-frekvens för PostgreSQL (daglig, timvis)
- [ ] Backup location (on-prem NAS, cloud)
- [ ] Retention policy (30 dagar, 1 år)
- [ ] Recovery Time Objective (RTO) och Recovery Point Objective (RPO)
- [ ] Disaster recovery plan

**Påverkar:**
- Data loss vid incident
- Compliance (data retention)
- Recovery-tid vid failure

---

### 10. Load Balancing för Jitsi

**Status:** 🟢 Kan beslutas efter PoC 5 (load testing)

**Förslag:** Ingen load balancing initialt (single Jitsi instance)
- Inte nämnt i arkitekturen

**Behöver besluta:**
- [ ] Single Jitsi instance eller multiple
- [ ] Load balancing-metod (round robin, least connections)
- [ ] Session affinity (sticky sessions)

**Påverkar:**
- Skalbarhet (max antal samtidiga möten)
- Redundancy (vad händer om Jitsi går ner)

---

## 📋 Sammanfattning - Prioriterad beslutslista

### Före Sprint 1 (KRITISKT)
1. ✅ **ADR-004: RabbitMQ** för event distribution
2. ✅ **ADR-006: Secrets Management** (Kubernetes Secrets)

### Före Sprint 2 (VIKTIGT)
3. ✅ **ADR-005: API Gateway** (YARP)
4. ✅ **Redis för caching** (beslut eller skippa)

### Före Sprint 3 (VIKTIGT)
5. ✅ **ADR-008: Monitoring** (Prometheus + Grafana)
6. ✅ **Logging infrastructure** (Serilog + ELK)

### Före Sprint 5 (VIKTIGT)
7. ✅ **Outlook integration approach** (Add-in typ)

### Före Sprint 7 (VIKTIGT)
8. ✅ **ADR-007: Container Orchestration** (Kubernetes)
9. ✅ **Backup & Disaster Recovery** strategi

### Efter PoC 5 (OPTIONAL)
10. ✅ **Jitsi Load Balancing** (beslut baserat på test)

---

## 🎯 Rekommenderad arbetsordning

### Nästa 24h
1. Fatta beslut om **RabbitMQ** (ADR-004)
2. Fatta beslut om **Secrets Management** (ADR-006)

**Motivering:** Båda behövs för Sprint 1 Foundation (Meeting Service + Processor)

### Vecka -2 (Setup-fas)
3. Fatta beslut om **API Gateway** (ADR-005)
4. Fatta beslut om **Redis** (eller skippa initialt)

**Motivering:** API Gateway behövs för routing, Redis nice-to-have men inte kritiskt

### Sprint 1-2
5. Fatta beslut om **Monitoring** (ADR-008)
6. Fatta beslut om **Logging** infrastructure

**Motivering:** Behövs för att följa system-hälsa under utveckling

---

## ❓ Frågor att besvara för varje beslut

### RabbitMQ (ADR-004)
- **Q:** Single instance eller clustered?
- **A:** Single instance initialt, clustered vid production (HA)
- **Q:** Vem äger deployment?
- **A:** DevOps (Johan)
- **Q:** Hur hanteras dead letter queue?
- **A:** Loggas och alertar till admin

### Secrets Management (ADR-006)
- **Q:** Kubernetes Secrets eller Azure Key Vault?
- **A:** Kubernetes Secrets (on-prem, inget Azure-dependency)
- **Q:** Hur ofta roteras secrets?
- **A:** Var 90:e dag för API keys
- **Q:** Vem har access till secrets?
- **A:** DevOps + CI/CD pipeline

### API Gateway (ADR-005)
- **Q:** YARP eller Ocelot?
- **A:** YARP (nyare, Microsoft-maintained)
- **Q:** Rate limiting på gateway-nivå?
- **A:** Ja, 100 req/min per användare
- **Q:** Auth på gateway eller per service?
- **A:** Både - gateway verifierar JWT, services verifierar claims

---

## 📝 Template för nästa ADR

```markdown
# ADR-004: Use RabbitMQ for Event Distribution

**Status:** Accepterad
**Datum:** 2025-02-XX
**Beslutsfattare:** Andreas Hebert, Pelle Ignatius

## Kontext och problem
Vi behöver en message bus för event-driven kommunikation mellan microservices.

## Beslut
Vi väljer RabbitMQ 3.12.

## Alternativ som övervägdes
1. Azure Service Bus (cloud-dependent)
2. Apache Kafka (overkill för vår skala)
3. Redis Pub/Sub (ingen persistence)

## Konsekvenser
### Positiva
- Mature, battle-tested
- Bra .NET-support
- Flexible routing

### Negativa
- Ytterligare infrastructure att drifta
- Learning curve för team

## Implementation
- Deploy via Docker
- Use fanout exchange för events
- Dead letter queue för failed messages
```

---

*Senast uppdaterad: 2025-02-11*
