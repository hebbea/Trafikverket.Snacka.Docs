# Arkitekturbeslut - Status

> Alla arkitekturbeslut för Snacka Integration Project

**Senast uppdaterad:** 2025-02-11  
**Status:** ✅ Alla kritiska beslut tagna!

---

## ✅ ALLA BESLUT TAGNA

### Kärnarkitektur
- ✅ **ADR-001:** .NET 10 Microservices-arkitektur
- ✅ **ADR-002:** PostgreSQL som primär databas
- ✅ **ADR-003:** OIDC med AD FS för autentisering
- ✅ **ADR-004:** RabbitMQ för messaging
- ✅ **ADR-005:** YARP som API Gateway
- ✅ **ADR-006:** Kubernetes deployment med GitOps

---

## Beslut tagna 2025-02-11

### 1. Exchange API-val
**Status:** ✅ Beslutat  
**Beslut:** **EWS (Exchange Web Services)**

**Motivering:**  
Exchange on-prem stödjer inte Graph API - endast EWS tillgängligt.

**Konsekvens:**
- Använd EWS SOAP API
- Managed API via EWS Managed API 2.2
- Authentication via service account

---

### 2. Outlook-integration-metod
**Status:** ✅ Beslutat  
**Beslut:** **Office Add-in**

**Motivering:**
- Modern lösning
- Centralt deploybar
- Bra användarupplevelse

**Konsekvens:**
- Utveckla Office Add-in manifest
- Deploy via Office 365 admin eller Exchange
- JavaScript/TypeScript för add-in logic

---

### 3. Deployment-plattform
**Status:** ✅ Beslutat  
**Beslut:** **Kubernetes (OpenShift) med GitOps**

**Detaljer:**
- **Miljöer:** Utveckling, Produktionstest, Produktion
- **GitOps:** ArgoCD
- **Paketformat:** Helm charts
- **Konfiguration:** Values-filer per miljö
- **Sealed Secrets:** Bitnami SealedSecrets för secrets management

**Konsekvens:**
- Helm charts för alla microservices
- ArgoCD Application definitions
- Values-filer: values-dev.yaml, values-test.yaml, values-prod.yaml
- Secrets krypterade med kubeseal

---

### 4. Secrets management
**Status:** ✅ Beslutat  
**Beslut:** **Bitnami SealedSecrets**

**Motivering:**
- GitOps-friendly (krypterade secrets i Git)
- Kubernetes-native
- Decentraliserad key management

**Konsekvens:**
- Kubeseal CLI för att kryptera secrets
- SealedSecret CRDs i Git
- Controller dekrypterar i klustret

---

### 5. Monitoring-stack
**Status:** ✅ Beslutat  
**Beslut:** Befintlig stack i klustret

**Verktyg:**
- **Metrics:** Prometheus + Grafana
- **Tracing:** OpenTelemetry
- **Alerting:** Grafana Alerts / AlertManager

**Konsekvens:**
- Instrumentera .NET services med OpenTelemetry
- Exportera metrics till Prometheus
- Skapa Grafana dashboards
- Konfigurera alerts för kritiska metrics

---

### 6. Jitsi Recording (Jibri)
**Status:** ✅ Beslutat  
**Beslut:** **Skippa i MVP, lägg till i v2**

**Motivering:**
- Policy säger inspelning OFF i MVP ändå
- Minskar komplexitet
- Kan läggas till senare utan att påverka arkitektur

**Konsekvens:**
- Ingen Jibri-installation i MVP
- Planera för recording i v2-backlog

---

## ADRs som ska skrivas

Nu när alla beslut är tagna, skriv följande ADRs:

### ADR-004: Use RabbitMQ for Messaging
**Prioritet:** Hög  
**Deadline:** Sprint 1  
**Ansvarig:** Andreas Hebert

**Innehåll:**
- Val av RabbitMQ över Kafka, Azure Service Bus
- Event patterns (pub/sub, work queues)
- Durability och reliability-konfiguration

---

### ADR-005: Use YARP as API Gateway
**Prioritet:** Hög  
**Deadline:** Sprint 1  
**Ansvarig:** Andreas Hebert

**Innehåll:**
- Val av YARP över Kong, Nginx, Ocelot
- Routing-strategi
- Rate limiting och auth middleware

---

### ADR-006: Kubernetes Deployment with GitOps
**Prioritet:** Hög  
**Deadline:** Sprint 1  
**Ansvarig:** Johan Hagman

**Innehåll:**
- Val av Kubernetes/OpenShift
- GitOps med ArgoCD
- Helm charts struktur
- Deployment-strategi (Rolling updates)
- SealedSecrets för secrets management

---

### ADR-007: Use EWS for Exchange Integration
**Prioritet:** Medel  
**Deadline:** Sprint 5  
**Ansvarig:** Andreas Hebert

**Innehåll:**
- Val av EWS (on-prem constraint)
- EWS Managed API 2.2
- Service account authentication
- Rate limiting hantering

---

### ADR-008: Office Add-in for Outlook
**Prioritet:** Medel  
**Deadline:** Sprint 5  
**Ansvarig:** Andreas Hebert

**Innehåll:**
- Val av Office Add-in över Outlook knapp
- Central deployment
- JavaScript/TypeScript stack
- Manifest-struktur

---

## ⏰ Framtida beslut (v2+)

### Jibri Recording
**När:** v2 planning  
**Vad:** Installera och konfigurera Jibri för inspelning

### Service Mesh
**När:** Efter MVP, vid skalbehov  
**Vad:** Utvärdera Istio eller Linkerd

### Event Sourcing
**När:** v3+  
**Vad:** Komplett audit trail med event store

---

## 📊 Sammanfattning

**Totalt antal beslut:** 11  
**Tagna beslut:** 11 (100%)  
**Kvarvarande:** 0

**Status:** ✅ **Redo för utveckling!**

### Nästa steg:
1. ✅ Alla arkitekturbeslut tagna
2. 📝 Skriv ADR-004 till ADR-008 (Sprint 1-5)
3. 🚀 Starta PoC 1-5 (Vecka -3)
4. 🛠️ Setup miljöer (Vecka -2)
5. 💻 Sprint 1 kickoff (Vecka 1)

---

*Senast uppdaterad: 2025-02-11*
