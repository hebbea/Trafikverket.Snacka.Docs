# Riskregister

> Identifierade risker och hanteringsstrategier för Snacka Integration Project

**Senast uppdaterad:** 2025-02-10  
**Ansvarig:** Johan Hagman

---

## Riskbedömning

**Sannolikhet:**
- 🔴 Hög (>50% chans)
- 🟡 Medel (20-50% chans)
- 🟢 Låg (<20% chans)

**Påverkan:**
- 🔥 Kritisk (projekt stoppar/försenat >4 veckor)
- ⚠️ Hög (försenat 2-4 veckor)
- ℹ️ Medel (försenat <2 veckor)
- ✓ Låg (minimal påverkan)

---

## Tekniska risker

### R-001: Jitsi klarar inte 5000 möten/dag
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
Jitsi-servern kanske inte har kapacitet att hantera 5000 möten/dag (peak ~2500 samtidiga möten).

**Indikationer:**
- Server CPU >80% under normal användning
- Höga svarstider vid mötesjoin
- Connection drops

**Mitigering:**
- **PoC 5:** Load test INNAN utveckling för att validera
- **Plan B:** Load balancing med flera Jitsi-servrar
- **Plan C:** Skala upp server-resurser (CPU, minne)

**Ansvarig:** Teknisk lead  
**Deadline:** Vecka -3 (PoC-fas)

---

### R-002: AD FS SAML-integration fungerar inte
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟢 Låg  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
AD FS-version kanske inte stödjer SAML 2.0 korrekt, eller claim mappings blir fel.

**Indikationer:**
- Inloggning via SAML failar
- Attribut (email, namn) inte mappas korrekt
- "Invalid SAML Response" errors

**Mitigering:**
- **PoC 1:** Validera SAML-integration INNAN utveckling
- **Plan B:** Använd OIDC istället (om AD FS 2016+)
- **Plan C:** Komplettera med lokal user database

**Ansvarig:** Teknisk lead  
**Deadline:** Vecka -3 (PoC-fas)

---

### R-003: Exchange API rate limits
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** ⚠️ Hög

**Beskrivning:**  
Exchange Graph API eller EWS kan throttle våra requests vid 5000 möten/dag.

**Indikationer:**
- HTTP 429 Too Many Requests
- Möten skapas med fördröjning
- Kalenderuppdateringar misslyckas intermittent

**Mitigering:**
- **Caching:** Cacha kalenderdata i Redis
- **Batch operations:** Gruppera requests
- **Exponential backoff:** Retry med delay vid 429
- **PoC 4:** Testa rate limits under PoC

**Ansvarig:** Utvecklare (Exchange integration)  
**Deadline:** Sprint 5

---

### R-004: Rocket.Chat webhook performance
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** ℹ️ Medel

**Beskrivning:**  
Rocket.Chat kan bli långsamt att posta meddelanden vid hög last.

**Indikationer:**
- Meddelanden postas med >10s delay
- Rocket.Chat API response time >2s

**Mitigering:**
- **Queue-baserad arkitektur:** RabbitMQ buffrar requests
- **Async processing:** Meeting Processor hanterar i bakgrunden
- **Retry logic:** Automatisk retry vid timeout

**Ansvarig:** Utvecklare (Rocket.Chat integration)  
**Deadline:** Sprint 3

---

### R-005: PostgreSQL prestanda
**Status:** 🟢 Låg risk  
**Sannolikhet:** 🟢 Låg  
**Påverkan:** ⚠️ Hög

**Beskrivning:**  
PostgreSQL kan få prestandaproblem vid ~2M meetings/år.

**Indikationer:**
- Slow queries (>1s)
- Connection pool exhausted
- High disk I/O

**Mitigering:**
- **Indexing:** Rätt indexes från start
- **Partitioning:** Partition per månad för meetings table
- **Connection pooling:** Npgsql med 100 connections/service
- **PoC 5:** Load test med realistisk data

**Ansvarig:** DBA / Utvecklare  
**Deadline:** Sprint 1-2

---

### R-006: Distribuerad debugging svårt
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🔴 Hög  
**Påverkan:** ℹ️ Medel

**Beskrivning:**  
Med microservices är det svårare att debugga problem som spänner över flera services.

**Indikationer:**
- Support kan inte följa request genom systemet
- Lång tid för root cause analysis

**Mitigering:**
- **Correlation ID:** Unikt ID följer med genom hela flödet
- **Distributed tracing:** OpenTelemetry + Jaeger
- **Structured logging:** Serilog med correlation ID i alla logs
- **Dashboards:** Grafana för att visualisera flöden

**Ansvarig:** DevOps lead  
**Deadline:** Sprint 1

---

## Organisatoriska risker

### R-007: Inte tillräckligt med .NET-utvecklare
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
Vi kanske inte kan allokera 3-5 utvecklare fullt ut under 16 veckor.

**Indikationer:**
- Utvecklare dras in på andra projekt
- Sjukdom eller föräldraledighet
- Attrition (utvecklare slutar)

**Mitigering:**
- **Allokering:** Säkra commitment från line managers NU
- **Buffer:** Planera för 4 veckor buffer i timeline
- **Plan B:** Externa konsulter (men dyrare)
- **Prioritering:** Frysa MVP-scope, skjut icke-kritiskt till v2

**Ansvarig:** Johan Hagman  
**Deadline:** Vecka -2

---

### R-008: Stakeholders ändrar krav mitt i projektet
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🔴 Hög  
**Påverkan:** ⚠️ Hög

**Beskrivning:**  
Stakeholders kan komma på nya features eller ändra MVP-scope under utveckling.

**Indikationer:**
- "Kan vi inte bara lägga till..."
- Nya use cases dyker upp
- MVP växer under projektet

**Mitigering:**
- **Frys MVP-scope:** Formellt beslut och sign-off (se [MVP scope](../06-mvp/scope.md))
- **Change control:** Nya features går automatiskt till v2-backlog
- **Kommunikation:** Veckovisa stakeholder-updates med progress
- **Demo:** Sprint reviews där stakeholders ser faktisk progress

**Ansvarig:** Johan Hagman  
**Deadline:** Vecka -1 (före Sprint 1)

---

### R-009: Testmiljöer inte tillgängliga
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** ⚠️ Hög

**Beskrivning:**  
Test-instanser av Rocket.Chat, Jitsi, Exchange kanske inte finns eller är dåligt konfigurerade.

**Indikationer:**
- Utvecklare testar mot produktion (farligt!)
- Test-miljö har olika konfiguration än prod
- Test-data trasigt

**Mitigering:**
- **Setup tidigt:** Allokera test-miljöer i Vecka -2
- **Docker Compose:** Lokal dev-miljö för utvecklare
- **Dedicated test-server:** Separata Rocket.Chat/Jitsi test-instanser
- **PoCs:** Validera test-miljöer under PoC-fas

**Ansvarig:** DevOps lead / IT Ops  
**Deadline:** Vecka -2

---

### R-010: IT Ops inte redo att drifta
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
Operations-team kanske inte har kompetens eller kapacitet att drifta microservices-arkitektur.

**Indikationer:**
- Ops-team inte involverade i planering
- Ingen deployment-process definierad
- Ingen monitoring uppsatt

**Mitigering:**
- **Involvera tidigt:** Ops i projektet från dag 1
- **Runbooks:** Komplett operations manual (se [07-operations/](../07-operations/))
- **Utbildning:** Ops får utbildning i Kubernetes, Docker, .NET
- **Hypercare:** Dev-team supportar Ops första 2 veckorna i prod

**Ansvarig:** Johan Hagman + Ops manager  
**Deadline:** Vecka 12 (före beta)

---

## Externa beroenden

### R-011: Service accounts ej beviljade i tid
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** ⚠️ Hög

**Beskrivning:**  
IT-säkerhetsteam kan ta lång tid att bevilja service accounts för Exchange, Rocket.Chat API, etc.

**Indikationer:**
- Security review-process tar >2 veckor
- Permissions ej godkända
- Dokumentation saknas för service accounts

**Mitigering:**
- **Tidigt:** Skicka requests i Vecka -3
- **Dokumentation:** Tydligt motivera varför vi behöver access
- **Escalation:** Involvera Johan Hagman om blocked
- **Plan B:** Använd mock services under utveckling

**Ansvarig:** Johan Hagman (escalation point)  
**Deadline:** Vecka -1

---

### R-012: Firewall-regler tar lång tid
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟡 Medel  
**Påverkan:** ℹ️ Medel

**Beskrivning:**  
Nätverk-team kan ha lång lead time för att öppna portar.

**Indikationer:**
- Change control-process tar >1 vecka
- Services kan inte kommunicera

**Mitigering:**
- **Tidigt:** Skicka firewall-requests i Vecka -2
- **Detaljerad spec:** Lista ALLA portar och flows (se [systems.md](../03-integration/systems.md))
- **Plan B:** VPN för dev/test-miljö

**Ansvarig:** DevOps lead  
**Deadline:** Vecka 0

---

## Säkerhetsrisker

### R-013: Secrets management
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟢 Låg  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
API keys, passwords och tokens kan läcka om ej hanterade säkert.

**Indikationer:**
- Secrets i kod eller config-filer
- Secrets i Git history
- Plaintext passwords i logs

**Mitigering:**
- **Kubernetes Secrets:** Använd för API keys, passwords
- **Azure Key Vault:** Alternativt för on-prem
- **Never in Git:** Secrets aldrig committade
- **.gitignore:** Blockera appsettings.Production.json
- **Security audit:** Före produktion

**Ansvarig:** Teknisk lead + Security team  
**Deadline:** Sprint 1

---

### R-014: GDPR-compliance
**Status:** 🟡 Aktiv  
**Sannolikhet:** 🟢 Låg  
**Påverkan:** 🔥 Kritisk

**Beskrivning:**  
Vi lagrar personuppgifter (namn, email, mötesinformation) som måste hanteras enligt GDPR.

**Indikationer:**
- Ingen data retention policy
- Ingen möjlighet att radera användardata
- PII i loggar

**Mitigering:**
- **Minimera PII i logs:** Endast user ID, inte namn/email
- **Retention policy:** Auto-delete gamla möten (ex: >2 år)
- **Right to deletion:** API endpoint för att radera användardata
- **Encryption at rest:** PostgreSQL krypterad
- **Legal review:** GDPR-konsult granskar före prod

**Ansvarig:** Johan Hagman + Legal/Compliance  
**Deadline:** Sprint 7

---

## Risk summary

**Kritiska risker (måste mitigeras):**
- R-001: Jitsi kapacitet
- R-002: AD FS SAML
- R-007: Utvecklarresurser
- R-010: Ops readiness
- R-013: Secrets management
- R-014: GDPR

**Action items:**
- [ ] PoC 1-5 genomförda (Vecka -3)
- [ ] Allokera utvecklare (Vecka -2)
- [ ] Beställ service accounts (Vecka -3)
- [ ] Sätt upp test-miljöer (Vecka -2)
- [ ] Involvera Ops-team (Vecka -1)
- [ ] Security audit planerad (Sprint 7)

---

## Risk review schedule

- **Veckovis:** Review av top 5 risker i sprint planning
- **Vid varje milestone:** Full risk review
- **Ad-hoc:** När nya risker identifieras

---

*Senast uppdaterad: 2025-02-10*
