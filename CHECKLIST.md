# Checklista: Färdig att börja koda?

> Använd denna checklista för att verifiera att projekteringsfasen är klar

**Status:** ⏳ Pågår  
**Målsättning:** Alla checkboxar ifyllda innan Sprint 1 startar

---

## ✅ Organisatoriskt

### Team och roller
- [ ] Projektägare identifierad: **Johan Hagman** ✅
- [ ] Kärnteam allokerat: **Johan, Andreas, Jimmy, Pelle** ✅
- [ ] Teknisk lead/arkitekt utsedd: [TBD]
- [ ] Scrum Master utsedd: [TBD]
- [ ] DevOps lead utsedd: [TBD]
- [ ] QA lead utsedd: [TBD]
- [ ] .NET utvecklare allokerade (3-5 st): [TBD antal]
- [ ] Utvecklare är committed 100% i 16 veckor
- [ ] RACI-matris dokumenterad: ✅ (se [team.md](docs/01-project/team.md))

### Budget och tidplan
- [ ] Budget godkänd ✅
- [ ] Tidplan godkänd ✅
- [ ] Resurser allokerade (personer × tid)
- [ ] Contingency-budget finns (för oväntade kostnader)
- [ ] Timeline accepterad av stakeholders

### Stakeholders
- [ ] Alla stakeholders identifierade: ✅ (se [stakeholders.md](docs/01-project/stakeholders.md))
- [ ] Kommunikationsplan godkänd
- [ ] IT Director involverad och supportive
- [ ] IT Ops informerade och redo att stödja
- [ ] Security team informerat

---

## ✅ Tekniskt

### MVP och scope
- [ ] MVP-scope definierat: ✅ (se [scope.md](docs/06-mvp/scope.md))
- [ ] User stories skrivna
- [ ] Acceptanskriterier dokumenterade
- [ ] MVP godkänt av stakeholders
- [ ] Scope är "frozen" (inga nya features under utveckling)
- [ ] v2-backlog skapad för features utanför MVP

### Arkitektur
- [ ] Arkitektur dokumenterad: ✅ (se [overview.md](docs/02-architecture/overview.md))
- [ ] Sekvensdiagram för huvudflöden klara: ✅
- [ ] Architecture Decision Records skrivna:
  - [x] ADR-001: .NET Microservices ✅
  - [x] ADR-002: PostgreSQL ✅
  - [x] ADR-003: OIDC med AD FS ✅
  - [ ] ADR-004: RabbitMQ
- [ ] Nätverksdiagram dokumenterat
- [ ] Säkerhetsanalys påbörjad

### API och kontrakt
- [ ] API-specifikation definierad (OpenAPI/Swagger)
- [ ] Event/Message-kontrakt dokumenterade
- [ ] Databas-schema designat (ER-diagram)
- [ ] Integration contracts mellan services definierade

### Proof of Concepts
- [ ] PoC 1: AD FS → Rocket.Chat SAML genomförd **[Status: ⏳]**
- [ ] PoC 2: Rocket.Chat → Jitsi JWT genomförd **[Status: ⏳]**
- [ ] PoC 3: Jitsi Webhooks genomförd **[Status: ⏳]**
- [ ] PoC 4: Outlook → Exchange API genomförd **[Status: ⏳]**
- [ ] PoC 5: Load testing 5000 möten/dag genomförd **[Status: ⏳]**
- [ ] Alla kritiska PoCs godkända (GO beslut)

---

## ✅ Miljö & Infrastruktur

### Utvecklingsmiljö
- [ ] Dev-miljö uppsatt ✅
- [ ] Docker Compose för lokal dev fungerar
- [ ] Alla utvecklare har tillgång till dev-miljö
- [ ] IDE och verktyg installerade (.NET 10 SDK, Visual Studio/Rider)

### Test-miljö
- [ ] Test-miljö uppsatt ✅
- [ ] Rocket.Chat test-instans tillgänglig
- [ ] Jitsi Meet test-instans tillgänglig
- [ ] Exchange test-miljö tillgänglig
- [ ] Test-användare skapade i AD

### CI/CD
- [ ] Git repos skapade (GitHub/Azure DevOps)
- [ ] CI/CD pipeline uppsatt (skelett)
- [ ] Build pipeline fungerar
- [ ] Test pipeline fungerar
- [ ] Deploy pipeline till test-miljö fungerar
- [ ] Container registry konfigurerat

### Databaser och messaging
- [ ] PostgreSQL-server provisionerad
- [ ] RabbitMQ-server provisionerad
- [ ] Redis-server provisionerad
- [ ] Connection strings konfigurerade (dev, test)
- [ ] Backup-strategi definierad

### Nätverk och säkerhet
- [ ] Firewall-regler identifierade: ✅ (se [systems.md](docs/03-integration/systems.md))
- [ ] Firewall-regler öppnade mellan services
- [ ] SSL-certifikat beställda
- [ ] SSL-certifikat installerade
- [ ] Secrets management-lösning vald (K8s secrets / Key Vault)

---

## ✅ Externa beroenden

### Service accounts och access
- [ ] Service account för Exchange skapad
- [ ] Service account har rätt permissions i Exchange
- [ ] API access till Rocket.Chat admin API beviljad
- [ ] Rocket.Chat API-token genererad
- [ ] Jitsi webhook-support aktiverad
- [ ] Jitsi JWT signing key genererad
- [ ] AD FS Relying Party Trust för Rocket.Chat skapad
- [ ] SAML claim mappings konfigurerade

### Kontakter
- [ ] Kontaktperson för Rocket.Chat identifierad
- [ ] Kontaktperson för Jitsi identifierad
- [ ] Kontaktperson för Exchange identifierad
- [ ] Kontaktperson för AD FS identifierad
- [ ] Kontaktperson för nätverk identifierad
- [ ] Kontaktperson för security identifierad

### Systemintegration
- [ ] Systemintegrationskarta komplett: ✅ (se [systems.md](docs/03-integration/systems.md))
- [ ] Alla system-versioner dokumenterade
- [ ] API-dokumentation för alla system tillgänglig
- [ ] Test-endpoints verifierade

---

## ✅ Dokumentation

### Teknisk dokumentation
- [ ] Projektöversikt (README): ✅
- [ ] Arkitekturöversikt: ✅
- [ ] API-kontrakt dokumenterade
- [ ] Databas-schema dokumenterat
- [ ] Sekvensdiagram för huvudflöden: ✅
- [ ] Deployment-arkitektur dokumenterad

### Operationell dokumentation
- [ ] Deployment guide påbörjad
- [ ] Runbook-template skapad: ✅ ([runbooks/](docs/07-operations/runbooks/))
- [ ] Monitoring-strategi dokumenterad
- [ ] Backup & restore-procedurer dokumenterade
- [ ] Incident response plan påbörjad

### Utvecklingsdokumentation
- [ ] Coding standards dokumenterade
- [ ] Git workflow dokumenterad
- [ ] Test-strategi dokumenterad: (se [testing-strategy.md](docs/04-development/testing-strategy.md))
- [ ] Code review-process definierad

---

## ✅ Risk & Kvalitet

### Risk-hantering
- [ ] Riskregister skapat: ✅ (se [risk-register.md](docs/08-risks/risk-register.md))
- [ ] Alla kritiska risker har mitigering
- [ ] Top 5 risker identifierade
- [ ] Risk review-schema definierat

### Kvalitetssäkring
- [ ] Test-strategi definierad (unit, integration, E2E)
- [ ] Test coverage-mål satt (>80% för unit tests)
- [ ] Performance-mål definierade (<2s response time, P95)
- [ ] Security audit planerad (Sprint 7)

---

## ✅ Kommunikation

### Interna kommunikation
- [ ] Slack-kanal skapad (#snacka-integration)
- [ ] Veckovisa status-möten bokade med IT Director
- [ ] Sprint ceremonies planerade (planning, review, retro)
- [ ] Kommunikationsmatris dokumenterad: ✅

### Användarkommunikation
- [ ] Beta-testare identifierade (50 st)
- [ ] Kommunikationsplan för användare: ✅ (se Start.md avsnitt 13)
- [ ] FAQ-template skapad
- [ ] Support-kanal definierad

---

## 🚨 GO/NO-GO beslut

### MUST (alla måste vara ✅)
- [ ] **Projektorganisation klar** (team, budget, tidplan)
- [ ] **MVP-scope godkänd** av stakeholders
- [ ] **Alla 5 PoCs genomförda och godkända**
- [ ] **Arkitektur dokumenterad** och godkänd
- [ ] **Dev och test-miljöer fungerande**
- [ ] **Alla kritiska externa beroenden lösta** (service accounts, access)

### SHOULD (minst 80% måste vara ✅)
- [ ] Detaljerad API-specifikation
- [ ] Runbooks påbörjade
- [ ] CI/CD pipeline fungerande
- [ ] Risk-mitigering för top 5 risker

---

## 📊 Status-översikt

**Färdigställande:** [___%] (räkna checkboxar)

**Blockers:**
- [Lista kritiska blockers här]

**Nästa steg:**
1. [Action item 1]
2. [Action item 2]
3. [Action item 3]

**Uppskattat klart-datum:** [YYYY-MM-DD]

---

## ✅ Slutgiltigt godkännande

När alla MUST-kriterier är ✅ → **Projektet är KLART att börja koda!** 🚀

**Godkänd av:**
- [ ] Johan Hagman (PO) - Datum: _______
- [ ] Teknisk lead - Datum: _______
- [ ] IT Director - Datum: _______

---

*Senast uppdaterad: 2025-02-10*
