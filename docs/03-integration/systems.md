# Systemintegrationskarta

> Översikt över alla system som integreras i Snacka-projektet

**Senast uppdaterad:** 2025-02-10

---

## Översikt

```
┌────────────────┐
│   Användare    │
└───────┬────────┘
        │
   ┌────┴─────┐
   │          │
┌──▼───┐  ┌──▼────┐
│Snacka│  │Outlook│
└──┬───┘  └──┬────┘
   │         │
   │    ┌────▼─────┐
   │    │Exchange  │
   │    └────┬─────┘
   │         │
   └────┬────┘
        │
   ┌────▼─────────┐
   │Integration-  │
   │lager (.NET)  │
   └────┬─────────┘
        │
   ┌────▼────┐  ┌──────┐
   │Snacka   │  │AD FS │
   │Meet     │  └──────┘
   └─────────┘
```

---

## System 1: Rocket.Chat (Snacka)

### Grundinformation
- **Syfte:** Chatt och samarbete
- **Leverantör:** Rocket.Chat (open source)
- **Version:** 8.1.0
- **Hosting:** On-prem, OpenShift kluster

### URLs
- **Produktion:** https://snacka.app.trafikverket.se
- **Test:** https://snacka-pt.app.trafikverket.se
- **Dev:** https://snacka-utv.app.trafikverket.se
- **Dev:** http://localhost:3000 (lokal Docker)

### Integration
**API:**
- **Typ:** REST API v1
- **Dokumentation:** https://developer.rocket.chat/reference/api
- **Auth:** Personal Access Token eller OAuth
- **Base URL:** `https://snacka.app.trafikverket.se.se/api/v1`

**Rate limits:**
- 60 requests/minut per användare
- 600 requests/minut per server

**Endpoints som behövs:**
```
POST /channels.create           - Skapa kanal
POST /chat.postMessage          - Posta meddelande
GET  /users.info                - Hämta användarinfo
PUT  /users.setStatus           - Sätt status
POST /commands.run              - Registrera slash command
GET  /channels.members          - Hämta kanalmedlemmar
```

### Credentials
- **Service account:** `snacka-integration@yourdomain.se`
- **API token:** [Lagras i secrets management]
- **Admin access:** Behövs för kanalskapande

### Kontaktperson
- **Namn:** Andreas Hebert
- **Roll:** Snacka-admin
- **Email:** andreas.hebert@trafikverket.se

### Beroenden
- PostgreSQL (för Snacka-data)
- MongoDB (om äldre version)
- AD FS (för SSO)

### Status
- [x] System identifierat
- [ ] API-access beviljad
- [ ] Service account skapad
- [x] Test-miljö tillgänglig
- [ ] PoC genomförd

---

## System 2: Jitsi Meet (Snacka Meet)

### Grundinformation
- **Syfte:** Video- och ljudmöten
- **Leverantör:** Jitsi (open source)
- **Version:** 2.0.10532
- **Hosting:** On-prem, OpenShift kluster

### URLs
- **Produktion:** https://meet.yourdomain.se
- **Test:** https://meet-test.yourdomain.se
- **Dev:** http://localhost:8443 (lokal Docker)

### Integration
**API:**
- **Typ:** REST API + JWT authentication
- **Dokumentation:** https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-ljm-api
- **Auth:** JWT tokens (vi genererar)
- **Base URL:** `https://snacka-integration.app.trafikverket.se/api`

**Webhooks:**
- **Supported events:** 
  - `participant_joined`
  - `participant_left`
  - `meeting_started`
  - `meeting_ended`
- **Webhook URL:** `https://snacka-api-gateway.trafikverket.se/webhooks/jitsi`

**JWT Claims:**
```json
{
  "context": {
    "user": {
      "id": "user_id",
      "name": "Display Name",
      "email": "user@domain.se",
      "moderator": true/false
    }
  },
  "room": "meeting_room_id",
  "iss": "snacka",
  "aud": "jitsi",
  "exp": 1234567890
}
```

### Credentials
- **JWT signing key:** [Lagras i secrets management]
- **Admin interface:** https://snacka-integration.app.trafikverket.se/admin

### Kapacitet
- **Max samtidiga möten:** [TBD - test i PoC 5]
- **Max deltagare/möte:** 50 (default Jitsi)
- **Recording:** Jibri installerad

### Kontaktperson
- **Namn:** Andreas Hebert
- **Roll:** Jitsi-admin
- **Email:** andreas.hebert@trafikverket.se

### Beroenden
- Prosody (XMPP server)
- Jicofo (conference focus)
- Jitsi Videobridge
- Jibri (för recording, optional)

### Status
- [x] System identifierat
- [ ] Webhook-support verifierad
- [ ] JWT-konfiguration klar
- [ ] Test-miljö tillgänglig
- [ ] PoC genomförd

---

## System 3: Microsoft Exchange

### Grundinformation
- **Syfte:** Email och kalender
- **Leverantör:** Microsoft
- **Version:** Exchange 2019
- **Hosting:** On-prem

### URLs
- **Exchange Admin Center:** https://ews.trafikverket.se/ecp
- **OWA:** https://webmail.trafikverket.se/owa
- **EWS endpoint:** https://ews.trafikverket.se/EWS/Exchange.asmx

### Integration
**API:**
- **Alternativ 1:** Exchange Web Services (EWS)
  - **Dokumentation:** https://learn.microsoft.com/en-us/exchange/client-developer/web-service-reference/web-services-reference-for-exchange
  - **Auth:** Basic auth eller OAuth
  
**Endpoints som behövs:**
```
POST /me/events                     - Skapa kalenderhändelse
PATCH /me/events/{id}               - Uppdatera händelse
GET /me/calendarView                - Hämta kalenderstatus
POST /me/sendMail                   - Skicka email
```

### Credentials
- **Service account:** `snacka-service@yourdomain.se`
- **Permissions:**
  - `Calendars.ReadWrite`
  - `Mail.Send`
  - Impersonation (för att skapa events å andra användares vägnar)

### Outlook Add-in
- **Typ:** Office Add-in
- **Deployment:** [Centrally deployed eller per user?]
- **Manifest URL:** [TBD]

### Rate Limits
- EWS: Throttling policies (varierar)

### Kontaktperson
- **Namn:** Johan Medin
- **Roll:** Exchange-admin
- **Email:** johan.medin@trafikverket.se
- **Telefon:** 57644

### Status
- [x] System identifierat
- [x] API-metod bestämd (EWS)
- [ ] Service account skapad
- [ ] Permissions beviljade
- [ ] Test-miljö tillgänglig
- [ ] PoC genomförd

---

## System 4: Active Directory Federation Services (AD FS)

### Grundinformation
- **Syfte:** Identitet och autentisering (IdP)
- **Leverantör:** Microsoft
- **Version:** Windows Server 2022
- **Hosting:** On-prem

### URLs
- **Federation metadata:** https://adfs.yourdomain.se/FederationMetadata/2007-06/FederationMetadata.xml
- **SAML endpoint:** https://adfs.yourdomain.se/adfs/ls
- **OIDC endpoint:** https://adfs.yourdomain.se/adfs/oauth2 (om Server 2016+)

### Integration
**SAML 2.0:**
- **Relying Party Trust:** Behöver skapas för Rocket.Chat
- **Claim rules:**
  ```
  AD Attribute → SAML Claim
  ─────────────────────────
  mail         → emailaddress
  displayName  → name
  sAMAccountName → username
  memberOf     → roles
  ```

**OIDC (om tillgängligt):**
- **Client ID:** [TBD]
- **Client Secret:** [TBD]
- **Scopes:** openid, profile, email

### Attribut som behövs
- **user_id:** Unikt användar-ID
- **email:** user@yourdomain.se
- **name:** Full Name
- **role:** admin, moderator, user

### Kontaktperson
- **Namn:** [TBD]
- **Roll:** AD FS-admin / Identity team
- **Email:** [TBD]
- **Telefon:** [TBD]

### Status
- [x] System identifierat
- [ ] SAML 2.0 support verifierad
- [ ] Relying Party Trust skapad för Rocket.Chat
- [ ] Claim mappings konfigurerade
- [ ] Test-användare tillgängliga
- [ ] PoC genomförd

---

## System 5: Active Directory (AD)

### Grundinformation
- **Syfte:** User directory
- **Leverantör:** Microsoft
- **Domain:** yourdomain.se
- **Domain Controllers:** [Lista DCs]

### Integration
- **Indirect:** Via AD FS (inte direkt mot AD)
- **Attribut från AD:**
  - sAMAccountName
  - mail
  - displayName
  - memberOf

### Grupper som behövs
Skapa eller identifiera AD-grupper för:
- **Snacka-Users:** Alla som får använda Snacka
- **Snacka-Admins:** Administratörer
- **Meeting-Moderators:** Användare som får vara meeting moderators

### Kontaktperson
- **Namn:** [TBD]
- **Roll:** AD-admin
- **Email:** [TBD]
- **Telefon:** [TBD]

### Status
- [x] System identifierat
- [ ] Grupper identifierade
- [ ] Test-användare skapade

---

## Nätverkskrav

### Firewall-regler som behövs

| Från | Till | Port | Protokoll | Syfte |
|------|------|------|-----------|-------|
| Integrationslager | Rocket.Chat | 443 | HTTPS | API calls |
| Integrationslager | Jitsi Meet | 443 | HTTPS | API calls |
| Integrationslager | Exchange | 443 | HTTPS | EWS/Graph API |
| Integrationslager | AD FS | 443 | HTTPS | Token validation |
| Integrationslager | PostgreSQL | 5432 | TCP | Database |
| Integrationslager | RabbitMQ | 5672 | AMQP | Messaging |
| Integrationslager | Redis | 6379 | TCP | Cache |
| Jitsi | Integrationslager | 443 | HTTPS | Webhooks |
| Users | Rocket.Chat | 443 | HTTPS | Web UI |
| Users | Jitsi | 443 | HTTPS | Meetings |

### DMZ vs Internal Network
```
DMZ:
- Rocket.Chat
- Jitsi Meet

Internal Network:
- Integrationslager
- PostgreSQL
- RabbitMQ
- Redis
- Exchange
- AD FS
```

### SSL Certificates
- [ ] Wildcard cert för *.yourdomain.se
- [ ] Eller separata certs för:
  - snacka.yourdomain.se
  - meet.yourdomain.se
  - api.yourdomain.se

---

## Beroenden och blockers

### Kritiskt före utveckling
- [ ] Service account för Exchange skapad
- [ ] API access till Rocket.Chat admin API
- [ ] Webhook access till Jitsi konfigurerad
- [ ] AD FS Relying Party Trust skapad
- [ ] Firewall-regler öppnade
- [ ] SSL-certifikat beställda och installerade

### Kontaktlista - extern support

| System | Kontakt | Behövs för | Status |
|--------|---------|------------|--------|
| Rocket.Chat | [TBD] | API access, slash commands | ⏳ |
| Jitsi Meet | [TBD] | Webhooks, JWT config | ⏳ |
| Exchange | [TBD] | Service account, permissions | ⏳ |
| AD FS | [TBD] | SAML config | ⏳ |
| Nätverk | [TBD] | Firewall rules | ⏳ |
| Säkerhet | [TBD] | SSL certs, security review | ⏳ |

---

*Senast uppdaterad: 2025-02-10*

## TODO
- [ ] Fyll i alla TBD-fält efter inventering
- [ ] Verifiera versioner av alla system
- [ ] Identifiera alla kontaktpersoner
- [ ] Boka möten med systemägare
- [ ] Genomföra PoCs för varje integration
