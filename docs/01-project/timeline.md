# Tidplan

## Övergripande tidslinje

**Totalt:** 19 veckor (från projektering till produktion)

```
Vecka -3 till 0:  Projektering och förberedelser
Vecka 1-16:       Utveckling (8 sprints)
Vecka 17-18:      Hypercare
Vecka 19+:        Kontinuerlig förbättring
```

## Detaljerad plan

### Pre-project: Projektering (Vecka -3 till 0)

#### Vecka -3: PoCs och beslut
**Mål:** Validera teknisk genomförbarhet

- [ ] PoC 1: AD FS → Rocket.Chat SAML (2-3 dagar)
- [ ] PoC 2: Rocket.Chat → Jitsi JWT (2-3 dagar)
- [ ] PoC 3: Jitsi → Webhook → Test endpoint (1-2 dagar)
- [ ] PoC 4: Outlook-tillägg → Exchange API (3-4 dagar)
- [ ] PoC 5: Load testing - 5000 möten/dag (2-3 dagar)
- [ ] Dokumentera alla PoC-resultat
- [ ] **Beslut: GO/NO-GO**

#### Vecka -2: Setup och förberedelser
**Mål:** Infrastruktur och miljöer redo

- [ ] Allokera utvecklarresurser (3-5 personer)
- [ ] Sätt upp Git repos
- [ ] Sätt upp CI/CD pipelines (skelett)
- [ ] Beställ/provisionera servrar:
  - PostgreSQL-server
  - RabbitMQ-server
  - Redis-server
  - VM:er för microservices
- [ ] Beställ SSL-certifikat
- [ ] Konfigurera dev-miljö
- [ ] Sätt upp test-miljö
- [ ] Lösa alla externa beroenden:
  - Service accounts för Exchange
  - API-access till Rocket.Chat
  - Webhook-access till Jitsi
  - AD FS Relying Party Trust

#### Vecka -1: Onboarding och planering
**Mål:** Team redo att börja utveckla

- [ ] Team kickoff-möte
- [ ] Genomgång av arkitektur
- [ ] Genomgång av kodstandarder
- [ ] Setup av utvecklarmiljöer (alla)
- [ ] Fördela user stories till teammedlemmar
- [ ] Sprint 1 planning

---

### Utveckling: 8 sprints (Vecka 1-16)

#### Sprint 1-2: Foundation (Vecka 1-4)
**Mål:** Grundläggande infrastruktur och API

**Deliverables:**
- [ ] PostgreSQL databas uppsatt och migrerad
- [ ] RabbitMQ konfigurerad
- [ ] Redis konfigurerad
- [ ] API Gateway (YARP) implementerad
- [ ] Meeting Service (CRUD för möten)
- [ ] Meeting Processor (worker service)
- [ ] Basic integration mot Jitsi (skapa rum)
- [ ] CI/CD pipeline fullt fungerande
- [ ] Health checks implementerade
- [ ] Logging (Serilog) konfigurerad

**Sprint 1 (Vecka 1-2):**
- Setup infrastruktur
- Databas schema + migrations
- Meeting Service API (POST /meetings, GET /meetings/{id})

**Sprint 2 (Vecka 3-4):**
- API Gateway med routing
- Meeting Processor worker
- Jitsi HTTP client
- RabbitMQ event publishing

#### Sprint 3-4: Spontana möten (Vecka 5-8)
**Mål:** /meet-kommando fungerar i Rocket.Chat

**Deliverables:**
- [ ] Rocket.Chat slash command (/meet)
- [ ] Meeting creation från Rocket.Chat
- [ ] Webhook Handler för Jitsi events
- [ ] Presence Service (basic - "i möte")
- [ ] Notifieringar i Rocket.Chat
- [ ] Logging av alla events
- [ ] **Alpha test med 10 användare**

**Sprint 3 (Vecka 5-6):**
- Rocket.Chat client implementation
- Slash command integration
- Message posting till kanaler

**Sprint 4 (Vecka 7-8):**
- Webhook Handler
- Presence Service
- Event consumers för meeting start/end

#### Sprint 5-6: Schemalagda möten (Vecka 9-12)
**Mål:** Outlook-integration fungerar

**Deliverables:**
- [ ] Outlook-tillägg/integration
- [ ] Exchange client implementation
- [ ] Automatisk kanalskapande
- [ ] Påminnelser 5 min innan möte
- [ ] Kalender-uppdatering med möteслänk
- [ ] **Beta test med 50 användare**

**Sprint 5 (Vecka 9-10):**
- Exchange client (EWS eller Graph API)
- Outlook add-in/button
- Kalender-integration

**Sprint 6 (Vecka 11-12):**
- Notification Service
- Scheduled reminders
- Beta test-förberedelser

#### Sprint 7-8: Polish & Produktion (Vecka 13-16)
**Mål:** Production-ready system

**Deliverables:**
- [ ] Load testing (5000 möten/dag)
- [ ] Security audit
- [ ] Penetration testing (om krävs)
- [ ] Performance optimization
- [ ] Komplett dokumentation:
  - API docs (Swagger)
  - Runbooks
  - Användarguider
  - Operations manual
- [ ] Monitoring dashboards (Grafana)
- [ ] Alerting konfigurerad
- [ ] Backup/restore testade
- [ ] **Production release**

**Sprint 7 (Vecka 13-14):**
- Load testing
- Performance optimization
- Security audit

**Sprint 8 (Vecka 15-16):**
- Final testing
- Documentation
- Production deployment

---

### Post-production (Vecka 17+)

#### Vecka 17-18: Hypercare
**Mål:** Stabilisera produktionen

- Daglig uppföljning av produktion
- On-call support
- Snabb fix av kritiska buggar
- Samla användarfeedback
- Daily status-möten
- Incident tracking

#### Vecka 19+: Kontinuerlig förbättring
**Mål:** Optimera baserat på verklig användning

- Analysera användningsmönster
- Performance tuning baserat på real data
- Planera v2-features baserat på feedback
- Dokumentera lessons learned
- Återgå till normal support-process

---

## Milestolpar

| Milstolpe | Datum | Status |
|-----------|-------|--------|
| Projekt GO/NO-GO | Vecka -3 | ⏳ Väntar |
| Miljöer klara | Vecka -2 | ⏳ Väntar |
| Team kickoff | Vecka -1 | ⏳ Väntar |
| Foundation klar | Vecka 4 | ⏳ Väntar |
| Alpha test (10 users) | Vecka 8 | ⏳ Väntar |
| Beta test (50 users) | Vecka 12 | ⏳ Väntar |
| Production release | Vecka 16 | ⏳ Väntar |
| Hypercare slut | Vecka 18 | ⏳ Väntar |

---

## Riskbuffer

- **Built-in slack:** 2 veckor (inkluderat i 16-veckors plan)
- **Contingency:** Om kritiska problem uppstår, kan vi skala ner MVP-scope
- **Fallback:** Flytta vissa features till v2 om nödvändigt

---

## Beroenden och blockers

### Kritiskt före Sprint 1
- [ ] Service account för Exchange API
- [ ] API access till Rocket.Chat admin API
- [ ] Webhook access till Jitsi
- [ ] AD FS Relying Party Trust konfigurerad
- [ ] Firewall-regler öppnade
- [ ] SSL-certifikat installerade
- [ ] PostgreSQL-server provisionerad
- [ ] Utvecklarteam allokerade

### Före beta test (Sprint 6)
- [ ] Test-miljö med real Rocket.Chat/Jitsi
- [ ] 50 beta-användare identifierade
- [ ] Support-process definierad
- [ ] Rollback-plan dokumenterad

### Före produktion (Sprint 8)
- [ ] Load testing godkänt (5000 möten/dag)
- [ ] Security audit godkänd
- [ ] Runbooks kompletta
- [ ] Monitoring konfigurerad
- [ ] Backup/restore testad

---

*Senast uppdaterad: 2025-02-10*
