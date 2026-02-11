# MVP Scope

> Minimum Viable Product för Snacka Integration Project

**Version:** 1.0  
**Status:** 🟡 Under diskussion  
**Target release:** Vecka 16

## MVP-definition

MVP är den **minsta** uppsättning funktioner som levererar **verkligt värde** till slutanvändare och som vi kan **validera** i produktion.

## IN SCOPE för MVP

### ✅ Epic 1: Spontana möten från Rocket.Chat

**User story:**
> Som medarbetare vill jag starta ett möte från en kanal för att snabbt samla teamet.

**Features:**
- [ ] `/meet` slash-kommando i Rocket.Chat
  - Skapar Jitsi-rum automatiskt
  - Postar möteslänk i aktuell kanal
  - Fungerar inom 5 sekunder
  
**Acceptanskriterier:**
- Användare kan skriva `/meet` i valfri kanal
- Möteslänk postas i kanalen
- Länk öppnar fungerande Jitsi-möte
- Användarens namn visas korrekt (från AD)
- Inga konfigurationssteg krävs av användare

**Tekniska krav:**
- Meeting Service (POST /meetings)
- Rocket.Chat slash command integration
- Jitsi room creation via API
- Basic logging

---

### ✅ Epic 2: Schemalagda möten från Outlook

**User story:**
> Som medarbetare vill jag boka ett Snacka Meet-möte i Outlook för att planera framtida möten.

**Features:**
- [ ] "Snacka Meet"-knapp i Outlook
  - Skapar Jitsi-rum
  - Uppdaterar kalenderinbjudan med möteslänk
  - Skapar/kopplar Rocket.Chat-kanal
  
- [ ] Kanal för mötet
  - Automatiskt skapad när möte bokas
  - Innehåller mötesinfo och länk
  - Alla inbjudna har åtkomst

- [ ] Påminnelse innan möte
  - Notifiering i Rocket.Chat 5 min innan
  - Klickbar "Gå med i möte"-knapp

**Acceptanskriterier:**
- Outlook-tillägg/knapp fungerar
- Möteslänk läggs automatiskt i kalender
- Deltagare får länken i sin kalenderinbjudan
- Kanal skapas och innehåller relevant info
- Påminnelse skickas punktligt

**Tekniska krav:**
- Outlook add-in eller tilläggsknapp
- Exchange API integration (EWS eller Graph)
- Meeting Service orchestration
- Notification Service för påminnelser
- Channel creation logic

---

### ✅ Epic 3: Grundläggande närvaro

**User story:**
> Som medarbetare vill jag se om kollegor är i möte för att inte störa dem.

**Features:**
- [ ] Status "I möte" i Rocket.Chat
  - Aktiveras automatiskt när användare går med i Jitsi
  - Uppdateras inom 10 sekunder
  - Återgår till "Tillgänglig" efter mötet

**Acceptanskriterier:**
- Status uppdateras korrekt
- Andra användare ser uppdaterad status
- Status återställs efter möte

**Tekniska krav:**
- Jitsi webhooks (participant_joined, participant_left)
- Webhook Handler service
- Presence Service
- Rocket.Chat status API

---

### ✅ Epic 4: Loggning och spårbarhet

**User story:**
> Som IT-support vill jag kunna spåra möten för att hjälpa användare vid problem.

**Features:**
- [ ] Korrelations-ID per möte
  - Unikt ID genereras för varje möte
  - Finns i alla loggar
  - Kan användas för felsökning

- [ ] Event logging
  - Möte skapat
  - Möte startat
  - Möte avslutat
  - Deltagare joined/left

**Acceptanskriterier:**
- Mötes-ID finns i både Rocket.Chat och Jitsi
- Loggar är sökbara via korrelations-ID
- Support kan hitta möte via användar-ID

**Tekniska krav:**
- Centraliserad logging (Serilog + Elasticsearch)
- Korrelations-ID genom hela flödet
- Searchable logs

---

## NOT IN SCOPE för MVP (v2+)

### ⏰ Kan vänta till v2

**Advanced features:**
- [ ] Avancerad statusaggregering (kalender + möte + manuell)
- [ ] Automatisk sammanfattning efter möte med deltagare och duration
- [ ] Inspelningshantering och lagring
- [ ] Policy-engine för externa deltagare
- [ ] Mötesstatistik och dashboards
- [ ] `/meet` med parametrar (ex: `/meet "Sprint Planning" 14:00`)
- [ ] Schemalagda påminnelser (ex: 15 min, 5 min, 1 min)
- [ ] Integration med andra kalendersystem (Google Calendar)

**Rationale:** Dessa funktioner är nice-to-have men inte kritiska för första release. Vi validerar först grundfunktionaliteten.

---

### ❌ INTE i scope (framtida visioner)

**Future features:**
- [ ] AI-transkribering av möten
- [ ] Automatisk mötesbokning baserat på kalendertillgänglighet
- [ ] Integration med projekt-verktyg (Trello, Jira, etc)
- [ ] Mötesanalytics (deltagande, duration, patterns)
- [ ] Virtual backgrounds för Jitsi
- [ ] Breakout rooms
- [ ] Polls och Q&A under möte
- [ ] Live translation

**Rationale:** Dessa är helt nya features som kräver betydande utveckling. Ska utvärderas efter MVP-success.

---

## Prioriteringsmatris

```
           │  Hög användning  │  Låg användning
───────────┼──────────────────┼──────────────────
Hög värde  │  🟢 MVP Prio 1   │  🟡 v2
           │  - Spontana möten│  - Stats
           │  - Schemalagda   │  - Policies
           │  - Status        │  - Inspelning
───────────┼──────────────────┼──────────────────
Låg värde  │  🟡 v2           │  🔴 Backlog
           │  - Avancerad     │  - AI features
           │    närvaro       │  - Breakout rooms
```

## Success criteria för MVP

### Funktionella kriterier
- [ ] 100% av spontana möten skapas utan fel
- [ ] 100% av schemalagda möten skapas utan fel
- [ ] 95% av statusuppdateringar sker inom 10 sekunder
- [ ] 100% av möten är spårbara via korrelations-ID

### Performance kriterier
- [ ] Möte skapas inom 5 sekunder (P95)
- [ ] API response time <2 sekunder (P95)
- [ ] System klarar 5000 möten/dag
- [ ] Uptime >99.5% under beta

### User acceptance
- [ ] 80% av beta-användare nöjda (survey)
- [ ] <5 support-ärenden/vecka under beta
- [ ] Användare förstår hur man bokar möte utan träning

## Release criteria

Innan MVP släpps till produktion:
- [ ] Alla MVP-features implementerade
- [ ] Unit test coverage >80%
- [ ] Integration tests passing
- [ ] Load test godkänt (5000 möten/dag)
- [ ] Security audit genomförd
- [ ] Beta test lyckad (50 användare, 2 veckor)
- [ ] Runbooks kompletta
- [ ] Användarguider klara
- [ ] Monitoring och alerting konfigurerad

## Timeline

**Sprint 1-2 (Vecka 1-4):** Foundation  
**Sprint 3-4 (Vecka 5-8):** Epic 1 (Spontana möten) + Epic 3 (Närvaro) + Epic 4 (Loggning)  
**Sprint 5-6 (Vecka 9-12):** Epic 2 (Schemalagda möten)  
**Sprint 7-8 (Vecka 13-16):** Polish & Release

---

## Stakeholder sign-off

| Stakeholder | Godkänd | Datum | Kommentar |
|-------------|---------|-------|-----------|
| Johan Hagman (PO) | ⏳ | - | - |
| Teknisk Lead | ⏳ | - | - |
| IT Director | ⏳ | - | - |

---

*Senast uppdaterad: 2025-02-10*
