# Sekvensdiagram: Schemalagt möte från Outlook

> Detaljerat flöde för hur ett möte skapas i Outlook och integreras med Snacka-ekosystemet

**Senast uppdaterad:** 2025-02-11

---

## Översikt

**Mål:** Användaren ska kunna boka ett möte i Outlook som automatiskt skapar ett Snacka Meet-rum och kopplar mötet till rätt Snacka-kanal.

**System involverade:**
- Microsoft Outlook / Exchange
- Snacka (Rocket.Chat)
- Snacka Meet (Jitsi Meet)
- Integrationslager (.NET microservices)
- IdP (AD FS - gemensam autentisering)

**Tidsåtgång:** <10 sekunder från "Snacka Meet" klick till möte bokat

---

## Sekvensdiagram

```
┌─────────┐  ┌─────────┐  ┌──────────────┐  ┌──────┐  ┌───────────┐  ┌────────┐
│Användare│  │ Outlook │  │Integrations- │  │ AD FS│  │  Snacka   │  │ Jitsi  │
│         │  │         │  │   lager      │  │      │  │  Meet     │  │        │
└────┬────┘  └────┬────┘  └──────┬───────┘  └───┬──┘  └─────┬─────┘  └───┬────┘
     │            │                │              │           │            │
     │ 1. Skapa   │                │              │           │            │
     │   möte     │                │              │           │            │
     ├───────────>│                │              │           │            │
     │            │                │              │           │            │
     │ 2. Klicka  │                │              │           │            │
     │   "Snacka  │                │              │           │            │
     │    Meet"   │                │              │           │            │
     ├───────────>│                │              │           │            │
     │            │                │              │           │            │
     │            │ 3. POST        │              │           │            │
     │            │   /meetings    │              │           │            │
     │            │   + user token │              │           │            │
     │            ├───────────────>│              │           │            │
     │            │                │              │           │            │
     │            │                │ 4. Validera  │           │            │
     │            │                │    token     │           │            │
     │            │                ├─────────────>│           │            │
     │            │                │              │           │            │
     │            │                │ 5. OK +      │           │            │
     │            │                │    claims    │           │            │
     │            │                │<─────────────┤           │            │
     │            │                │              │           │            │
     │            │                │ 6. POST      │           │            │
     │            │                │   /rooms     │           │            │
     │            │                │   (JWT)      │           │            │
     │            │                ├──────────────────────────────────────>│
     │            │                │              │           │            │
     │            │                │ 7. Room URL  │           │            │
     │            │                │   + JWT      │           │            │
     │            │                │<──────────────────────────────────────┤
     │            │                │              │           │            │
     │            │                │ 8. POST      │           │            │
     │            │                │   /channels  │           │            │
     │            │                ├──────────────────────────>│            │
     │            │                │              │           │            │
     │            │                │ 9. Channel   │           │            │
     │            │                │    created   │           │            │
     │            │                │<──────────────────────────┤            │
     │            │                │              │           │            │
     │            │                │10. POST msg  │           │            │
     │            │                │   (meeting   │           │            │
     │            │                │    info)     │           │            │
     │            │                ├──────────────────────────>│            │
     │            │                │              │           │            │
     │            │11. PATCH       │              │           │            │
     │            │   calendar     │              │           │            │
     │            │   (add link)   │              │           │            │
     │            │<───────────────┤              │           │            │
     │            │                │              │           │            │
     │12. Möte    │                │              │           │            │
     │   uppdaterat│               │              │           │            │
     │<───────────┤                │              │           │            │
     │            │                │              │           │            │
     │            │                │13. Notifiera │           │            │
     │            │                │   deltagare  │           │            │
     │            │                ├──────────────────────────>│            │
     │            │                │              │           │            │
     │            │                │              │           │14. Notify  │
     │            │                │              │           │   in app   │
     │<───────────────────────────────────────────────────────┤            │
     │            │                │              │           │            │
```

---

## Detaljerad flödesbeskrivning

### Steg 1-2: Användarinteraktion i Outlook

**Vad händer:**
1. Användaren skapar ett möte i Outlook-kalendern
2. Fyller i titel, tid, deltagare
3. Klickar på "Snacka Meet"-knappen (Outlook add-in)

**Tekniskt:**
- Outlook add-in fångar event
- Samlar mötesdata: titel, start/slut-tid, deltagare
- Hämtar användarens OIDC access token

---

### Steg 3: Outlook → Integrationslager

**Request:**
```http
POST https://snacka-api.domain.se/api/meetings
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json

{
  "title": "Sprint Planning",
  "start": "2025-02-11T14:00:00Z",
  "end": "2025-02-11T15:00:00Z",
  "organizer": "john.doe@domain.se",
  "attendees": [
    "jane.smith@domain.se",
    "bob.jones@domain.se"
  ],
  "calendarEventId": "AAMkAGI1..."
}
```

**Syfte:**
- Skicka mötesdata till integrationslager
- Token används för autentisering

---

### Steg 4-5: Token-validering

**Integrationslager → AD FS:**
- Validerar JWT token mot AD FS
- Verifierar issuer, audience, signature
- Extraherar claims (user-ID, groups)

**Response från AD FS:**
```json
{
  "valid": true,
  "claims": {
    "sub": "john.doe@domain.se",
    "email": "john.doe@domain.se",
    "name": "John Doe",
    "groups": ["Meeting-Moderators"]
  }
}
```

**Nyckelbeslut:**
- Är användaren mötesägare? (från organizer)
- Ska användaren ha moderator-rättigheter i Jitsi? (från groups)

---

### Steg 6-7: Skapa Jitsi-rum

**Integrationslager → Jitsi API:**

**JWT token genereras:**
```javascript
{
  "context": {
    "user": {
      "id": "john.doe@domain.se",
      "name": "John Doe",
      "email": "john.doe@domain.se",
      "moderator": true  // från "Meeting-Moderators" grupp
    }
  },
  "room": "snacka-20250211-a7b3c2d1",  // unikt mötes-ID
  "iss": "snacka",
  "aud": "jitsi",
  "exp": 1707667200
}
```

**Request:**
```http
POST https://meet.domain.se/api/rooms
Content-Type: application/json

{
  "roomId": "snacka-20250211-a7b3c2d1",
  "jwt": "eyJhbGciOiJIUzI1NiIs...",
  "settings": {
    "recording": false,  // från policy
    "waitingRoom": false,  // internt möte
    "muteOnEntry": true
  }
}
```

**Response:**
```json
{
  "roomUrl": "https://meet.domain.se/snacka-20250211-a7b3c2d1",
  "jwt": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Policy-utvärdering:**
- Inspelning: OFF (standard för interna möten)
- Väntrum: OFF (inga externa deltagare)
- Mute on entry: ON (standard)

---

### Steg 8-9: Skapa Snacka-kanal

**Integrationslager → Rocket.Chat API:**

**Request:**
```http
POST https://snacka.domain.se/api/v1/channels.create
X-Auth-Token: admin-token
Content-Type: application/json

{
  "name": "meeting-sprint-planning-2025-02-11",
  "members": [
    "john.doe",
    "jane.smith",
    "bob.jones"
  ],
  "readOnly": false
}
```

**Response:**
```json
{
  "channel": {
    "_id": "ByehQjC44FwMeiLbX",
    "name": "meeting-sprint-planning-2025-02-11",
    "t": "p",  // private
    "msgs": 0,
    "u": {
      "_id": "integration-bot",
      "username": "snacka-bot"
    },
    "ts": "2025-02-11T13:45:00.000Z"
  },
  "success": true
}
```

**Kanal-inställningar:**
- Namn: Auto-genererat från titel + datum
- Typ: Privat (endast inbjudna)
- Medlemmar: Alla meetingsdeltagare

---

### Steg 10: Posta mötesinfo i kanal

**Integrationslager → Rocket.Chat:**

```http
POST https://snacka.domain.se/api/v1/chat.postMessage
X-Auth-Token: admin-token
Content-Type: application/json

{
  "channel": "ByehQjC44FwMeiLbX",
  "text": "📅 **Möte: Sprint Planning**\n\n🕐 Tid: 2025-02-11 14:00-15:00\n👥 Deltagare: John Doe, Jane Smith, Bob Jones\n\n🎥 [Gå med i mötet](https://meet.domain.se/snacka-20250211-a7b3c2d1)\n\n💡 Tips: Mötet startar automatiskt när det är dags. Du får en påminnelse 5 minuter innan."
}
```

**Visuell representation i Snacka:**
```
┌────────────────────────────────────────┐
│ 📅 Möte: Sprint Planning              │
│                                        │
│ 🕐 Tid: 2025-02-11 14:00-15:00        │
│ 👥 Deltagare: John, Jane, Bob         │
│                                        │
│ [Gå med i mötet]                      │
│                                        │
│ 💡 Tips: Du får påminnelse 5 min      │
│    innan mötet                         │
└────────────────────────────────────────┘
```

---

### Steg 11-12: Uppdatera Outlook-kalender

**Integrationslager → Exchange API:**

**Request:**
```http
PATCH https://ews.domain.se/api/v2.0/me/events/AAMkAGI1...
Authorization: Bearer exchange-token
Content-Type: application/json

{
  "body": {
    "contentType": "HTML",
    "content": "<h3>Gå med i Snacka Meet</h3><p><a href='https://meet.domain.se/snacka-20250211-a7b3c2d1'>Klicka här för att gå med</a></p><p>Eller diskutera i <a href='https://snacka.domain.se/channel/meeting-sprint-planning-2025-02-11'>Snacka-kanalen</a></p>"
  }
}
```

**Resultat i Outlook:**
```
Möte: Sprint Planning
Tid: 2025-02-11 14:00-15:00
Deltagare: John Doe, Jane Smith, Bob Jones

─────────────────────────────────
Gå med i Snacka Meet
[Klicka här för att gå med]

Eller diskutera i Snacka-kanalen
─────────────────────────────────
```

**Deltagare får:**
- Uppdaterad kalenderinbjudan med möteslänk
- Email-notifiering (om Outlook-inställningar)

---

### Steg 13-14: Notifiera deltagare i Snacka

**Integrationslager → Rocket.Chat:**

För varje deltagare:
```http
POST https://snacka.domain.se/api/v1/chat.postMessage
X-Auth-Token: admin-token
Content-Type: application/json

{
  "channel": "@jane.smith",  // DM
  "text": "📅 Du har blivit inbjuden till möte: **Sprint Planning**\n\n🕐 Tid: 2025-02-11 14:00-15:00\n\n[Öppna kanal](https://snacka.domain.se/channel/meeting-sprint-planning-2025-02-11)"
}
```

**Notifiering i Snacka-appen:**
```
┌─────────────────────────────────┐
│ 🔔 Ny mötesbokning             │
│                                 │
│ Sprint Planning                 │
│ 2025-02-11 14:00-15:00         │
│                                 │
│ [Öppna kanal]  [Avvisa]        │
└─────────────────────────────────┘
```

---

## Nyckelbeslut för arkitektur

### 1. Tillägg eller bot - Outlook-integration

**Valt:** Outlook add-in (Office Add-in)

**Alternativ:**
- **Bot i Exchange** (svårare att utveckla)
- **Manuell kopiering** (dålig UX)

**Motivering:**
- Lättare för användare (en knapp)
- Bättre kontroll över UX
- Kan deployas centralt

---

### 2. Ägarskap av möteskontext

**Beslut:** Snacka äger kanalen, Snacka Meet endast medietjänst

**Implikationer:**
- Mötes-metadata lagras i integrationslager
- Jitsi vet ingenting om kontext utöver JWT
- Historik sparas i Snacka-kanal

**Fördelar:**
- Separation of concerns
- Jitsi kan bytas ut utan att förlora historik
- Enklare att söka efter möten

---

### 3. Statuslogik - centraliserad

**Beslut:** Närvaro och notifieringar beräknas centralt i Presence Service

**Källor:**
- Aktivt Jitsi-möte (via webhook)
- Exchange kalender (via polling)
- Manuell status i Snacka

**Prioritet:**
1. Aktivt möte → "I möte" 🔴
2. Kalender upptagen → "Upptagen" 🟡
3. Manuell status → Vad användaren satt 🟢

---

### 4. Policyhantering - centraliserad

**Beslut:** Standardinställningar styrs från integrationslager

**Policy-exempel:**
```yaml
meetings:
  internal:
    recording: false
    waitingRoom: false
    muteOnEntry: true
  
  external:
    recording: false
    waitingRoom: true
    muteOnEntry: true
    requireApproval: true
```

**Fördelar:**
- En plats att ändra inställningar
- Konsistent beteende
- Audit trail av policy-ändringar

---

## Felhantering

### Scenario 1: Jitsi-rum kan inte skapas

**Symptom:** Steg 6 failar

**Fallback:**
1. Retry 3 gånger med exponential backoff
2. Om fortfarande fail: Skapa möte utan Jitsi-länk
3. Notifiera admin i #snacka-admin-alerts
4. Användare får meddelande: "Mötet bokades men video-länk saknas. Kontakta IT-support."

**Logging:**
```json
{
  "event": "meeting_creation_failed",
  "meetingId": "snacka-20250211-a7b3c2d1",
  "error": "Jitsi API timeout",
  "retries": 3,
  "timestamp": "2025-02-11T13:45:30Z"
}
```

---

### Scenario 2: Kanal kan inte skapas

**Symptom:** Steg 8 failar

**Fallback:**
1. Mötet skapas ändå (Jitsi-rum finns)
2. Länk skickas som DM till alla deltagare
3. Manual channel creation försök var 5:e minut
4. Admin notifieras

---

### Scenario 3: Kalender kan inte uppdateras

**Symptom:** Steg 11 failar

**Fallback:**
1. Retry 3 gånger
2. Om fail: Skicka länk via email istället
3. Mötet fungerar fortfarande (Jitsi + Snacka OK)
4. Användare får meddelande: "Möteslänk skickad via email"

---

## Performance-krav

### Timing-mål

| Steg | Mål | P95 | Max |
|------|-----|-----|-----|
| Token validation | <200ms | 300ms | 500ms |
| Jitsi room creation | <1s | 1.5s | 2s |
| Channel creation | <500ms | 800ms | 1s |
| Calendar update | <1s | 1.5s | 2s |
| **Total** | **<5s** | **7s** | **10s** |

### Skalning

**Design för:**
- 5000 möten/dag = ~208 möten/timme
- Peak: 10 möten/minut
- Concurrent API calls: 50-100

**Bottlenecks:**
- Exchange API (rate limiting)
- PostgreSQL writes (loggning)

**Mitigering:**
- RabbitMQ buffrar requests
- Async processing av non-critical tasks
- Connection pooling

---

## Loggning och spårbarhet

### Korrelations-ID genom hela flödet

**Exempel:**
```
meetingId: snacka-20250211-a7b3c2d1

Loggar:
- Integrationslager: "Meeting created: snacka-20250211-a7b3c2d1"
- Jitsi: "Room created: snacka-20250211-a7b3c2d1"
- Rocket.Chat: "Channel linked: snacka-20250211-a7b3c2d1"
- Exchange: "Calendar updated: snacka-20250211-a7b3c2d1"
```

**Support kan:**
1. Få meetingId från användare
2. Söka i Elasticsearch: `meetingId:snacka-20250211-a7b3c2d1`
3. Se hela flödet från start till slut
4. Identifiera var något gick fel

---

## Säkerhet

### Token-hantering

**OIDC Access Token:**
- Används för user authentication
- Valideras mot AD FS
- Expiry: 1 timme

**Jitsi JWT:**
- Genereras on-the-fly
- Innehåller user context från OIDC
- Expiry: 1 timme (mötets duration + buffer)

**Exchange Token:**
- Service account token
- Används för calendar updates
- Stored in Kubernetes secrets

### Data i transit

- TLS 1.2+ för all kommunikation
- JWT signed med RS256
- Secrets aldrig i logs

---

*Senast uppdaterad: 2025-02-11*
