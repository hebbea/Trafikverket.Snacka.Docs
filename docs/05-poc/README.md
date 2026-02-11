# Proof of Concepts (PoCs)

> Tekniska valideringsprojekt före kodstart

## Översikt

Innan vi börjar utveckla integrationslagret måste vi validera att alla kritiska integrationer fungerar. Dessa PoCs ska genomföras under **Vecka -3** (projektets pre-fas).

**Total tid:** ~3 veckor  
**Ansvarig:** Teknisk lead + utvecklare

---

## PoC-lista

| # | Namn | Status | Prioritet | Tid | Ansvarig |
|---|------|--------|-----------|-----|----------|
| 1 | AD FS → Rocket.Chat SAML | ⏳ Ej startad | 🔴 Kritisk | 2-3 dagar | TBD |
| 2 | Rocket.Chat → Jitsi JWT | ⏳ Ej startad | 🔴 Kritisk | 2-3 dagar | TBD |
| 3 | Jitsi Webhooks | ⏳ Ej startad | 🔴 Kritisk | 1-2 dagar | TBD |
| 4 | Outlook → Exchange API | ⏳ Ej startad | 🔴 Kritisk | 3-4 dagar | TBD |
| 5 | Load testing 5000 möten/dag | ⏳ Ej startad | 🟡 Viktig | 2-3 dagar | TBD |

**GO/NO-GO beslut:** Alla kritiska PoCs måste vara godkända innan vi startar utveckling.

---

## PoC-001: AD FS → Rocket.Chat SAML

**Syfte:** Validera att användare kan logga in i Rocket.Chat med AD-konton via SAML

**Omfattning:**
1. Konfigurera AD FS Relying Party Trust för Rocket.Chat
2. Konfigurera SAML i Rocket.Chat
3. Testa inloggning med AD-användare
4. Verifiera att attribut mappas korrekt:
   - Email
   - Namn (display name)
   - Roll (admin, user, moderator)
   - User ID

**Framgångskriterier:**
- [ ] Användare kan logga in med AD-konto
- [ ] Email visas korrekt i Rocket.Chat-profil
- [ ] Användarnamn sätts automatiskt från AD
- [ ] Roller mappas korrekt

**Tekniska anteckningar:**
```xml
<!-- AD FS Claim Rules som behövs -->
<ClaimRule>
  <InputClaim>mail → emailaddress</InputClaim>
  <InputClaim>displayName → name</InputClaim>
  <InputClaim>sAMAccountName → username</InputClaim>
  <InputClaim>memberOf → roles</InputClaim>
</ClaimRule>
```

**Risker:**
- AD FS-version stödjer inte SAML 2.0 korrekt
- Rocket.Chat SAML-konfiguration komplex

**Fallback:**
- Använd OIDC istället för SAML (om AD FS 2016+)

**Se:** [poc-001-adfs-saml.md](poc-001-adfs-saml.md) för fullständig rapport

---

## PoC-002: Rocket.Chat → Jitsi JWT

**Syfte:** Validera att Rocket.Chat kan generera JWT-tokens för Jitsi-möten

**Omfattning:**
1. Skapa JWT-token generation i Rocket.Chat (app eller server-side)
2. Konfigurera Jitsi för JWT-validering
3. Testa att möte kan skapas med token
4. Verifiera att moderator-claim fungerar

**Framgångskriterier:**
- [ ] JWT-token genereras med rätt claims
- [ ] Jitsi accepterar token
- [ ] Användare kan gå med i möte med token
- [ ] Moderator-rättigheter fungerar baserat på token

**Tekniska anteckningar:**
```javascript
// JWT claims som behövs
{
  "context": {
    "user": {
      "id": "user_from_saml",
      "name": "Full Name",
      "email": "user@domain.se",
      "moderator": true/false
    }
  },
  "room": "meeting_id",
  "iss": "snacka",
  "aud": "jitsi",
  "exp": timestamp + 3600
}
```

**Risker:**
- JWT-signing key management komplex
- Token expiry-hantering

**Fallback:**
- Använd Jitsi REST API istället (mindre säkert men enklare)

**Se:** [poc-002-rocketchat-jwt.md](poc-002-rocketchat-jwt.md) för fullständig rapport

---

## PoC-003: Jitsi Webhooks

**Syfte:** Validera att vi kan ta emot events från Jitsi när möten startar/slutar

**Omfattning:**
1. Konfigurera Jitsi för att skicka webhooks
2. Sätt upp test-endpoint (minimal .NET API)
3. Testa att events kommer fram:
   - `participant_joined`
   - `participant_left`
   - `meeting_ended`
4. Verifiera payload-struktur

**Framgångskriterier:**
- [ ] Webhooks aktiverade i Jitsi
- [ ] Test-endpoint tar emot events
- [ ] Payload innehåller nödvändig data (user_id, meeting_id, timestamp)
- [ ] Events kommer inom 5 sekunder

**Tekniska anteckningar:**
```json
// Exempel event payload
{
  "event": "participant_joined",
  "meeting_id": "abc123",
  "user_id": "user@domain.se",
  "timestamp": "2025-02-10T14:30:00Z"
}
```

**Risker:**
- Jitsi-version kanske inte stödjer webhooks
- Prosody-modul behöver installeras

**Fallback:**
- Polling-baserad lösning (mindre real-time)

**Se:** [poc-003-jitsi-webhooks.md](poc-003-jitsi-webhooks.md) för fullständig rapport

---

## PoC-004: Outlook → Exchange API

**Syfte:** Validera att vi kan skapa/uppdatera kalenderhändelser programmatiskt

**Omfattning:**
1. Skapa service account i Exchange
2. Testa EWS eller Graph API
3. Skapa kalenderhändelse
4. Uppdatera händelse med möteslänk i body
5. Testa att deltagare får uppdaterad inbjudan

**Framgångskriterier:**
- [ ] Service account har rätt permissions
- [ ] Kan skapa kalenderhändelse via API
- [ ] Kan uppdatera body med möteslänk
- [ ] Deltagare får uppdaterad kalenderinbjudan
- [ ] Outlook-tillägg (eller knapp) kan trigga API

**Tekniska anteckningar:**
```csharp
// EWS exempel
var appointment = new Appointment(service);
appointment.Subject = "Snacka Meet";
appointment.Body = "Join: https://meet.domain.se/abc123";
appointment.Start = DateTime.Now.AddHours(1);
appointment.RequiredAttendees.Add("user@domain.se");
await appointment.Save(SendInvitationsMode.SendToAllAndSaveCopy);
```

**Risker:**
- Permissions svåra att få rätt
- EWS deprecated (använd Graph API istället)
- Rate limiting från Exchange

**Fallback:**
- Manuell länkning via email istället (sämre UX)

**Se:** [poc-004-outlook-exchange.md](poc-004-outlook-exchange.md) för fullständig rapport

---

## PoC-005: Load testing 5000 möten/dag

**Syfte:** Validera att arkitekturen klarar designmålet

**Omfattning:**
1. Sätt upp minimal test-miljö med:
   - Meeting Service (mock)
   - PostgreSQL
   - RabbitMQ
2. Simulera 5000 möten över 8 timmar (peak: 10 möten/minut)
3. Mät:
   - API response time
   - Database connections
   - CPU/minne
   - Queue depth

**Framgångskriterier:**
- [ ] API response time <2s vid P95
- [ ] Database connections <100 samtidigt
- [ ] CPU <70% genomsnitt
- [ ] Ingen message loss i RabbitMQ
- [ ] System återhämtar sig efter spike

**Tekniska anteckningar:**
```bash
# Load test tool
k6 run --vus 50 --duration 8h load-test.js
```

**Risker:**
- Mock-test kanske inte reflekterar real load
- Jitsi/Rocket.Chat blir bottleneck

**Fallback:**
- Skala horisontellt (fler service-instanser)
- Cache mer aggressivt

**Se:** [poc-005-load-testing.md](poc-005-load-testing.md) för fullständig rapport

---

## GO/NO-GO beslutskriterier

### MUST (alla måste vara gröna)
- ✅ PoC-001: AD FS SAML fungerar
- ✅ PoC-002: JWT-generation fungerar
- ✅ PoC-003: Webhooks fungerar
- ✅ PoC-004: Exchange API fungerar

### SHOULD (minst 1 av 1)
- ✅ PoC-005: Load test godkänt

### Beslut
Om alla MUST är gröna → **GO för projektet**  
Om någon MUST är röd → **Lös problemet eller NO-GO**

---

## Template

Se [poc-template.md](../templates/poc-template.md) för mall att använda vid varje PoC.

---

*Senast uppdaterad: 2025-02-10*
