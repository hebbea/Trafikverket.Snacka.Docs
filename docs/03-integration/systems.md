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
- **Version:** [TBD - fyll i efter inventering]
- **Hosting:** On-prem, [server-namn/IP]

### URLs
- **Produktion:** https://snacka.yourdomain.se
- **Test:** https://snacka-test.yourdomain.se
- **Dev:** http://localhost:3000 (lokal Docker)

### Integration
**API:**
- **Typ:** REST API v1
- **Dokumentation:** https://developer.rocket.chat/reference/api
- **Auth:** Personal Access Token eller OAuth
- **Base URL:** `https://snacka.yourdomain.se/api/v1`

**Rate limits:**
- 60 requests/minut per användare
- 600 requests/minut per server

**Endpoints som behövs:**
```
POST /channels.create          - Skapa kanal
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
- **Namn:** [TBD]
- **Roll:** Rocket.Chat-admin
- **Email:** [TBD]
- **Telefon:** [TBD]

### Beroenden
- PostgreSQL (för Rocket.Chat-data)
- MongoDB (om äldre version)
- AD FS (för SSO)

### Status
- [x] System identifierat
- [ ] API-access beviljad
- [ ] Service account skapad
- [ ] Test-miljö tillgänglig
- [ ] PoC genomförd

---

## System 2: Jitsi Meet (Snacka Meet)

### Grundinformation
- **Syfte:** Video- och ljudmöten
- **Leverantör:** Jitsi (open source)
- **Version:** [TBD]
- **Hosting:** On-prem, [server-namn/IP]

### URLs
- **Produktion:** https://meet.yourdomain.se
- **Test:** https://meet-test.yourdomain.se
- **Dev:** http://localhost:8443 (lokal Docker)

### Integration
**API:**
- **Typ:** REST API + JWT authentication
- **Dokumentation:** https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-ljm-api
- **Auth:** JWT tokens (vi genererar)
- **Base URL:** `https://meet.yourdomain.se/api`

**Webhooks:**
- **Supported events:** 
  - `participant_joined`
  - `participant_left`
  - `meeting_started`
  - `meeting_ended`
- **Webhook URL:** `https://api-gateway.yourdomain.se/webhooks/jitsi`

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
- **Admin interface:** https://meet.yourdomain.se/admin

### Kapacitet
- **Max samtidiga möten:** [TBD - test i PoC 5]
- **Max deltagare/möte:** 50 (default Jitsi)
- **Recording:** ❌ Jibri INTE installerad i MVP (läggs till i v2)? [TBD]

### Kontaktperson
- **Namn:** [TBD]
- **Roll:** Jitsi-admin
- **Email:** [TBD]
- **Telefon:** [TBD]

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
- **Version:** [Exchange 2016/2019/Online?]
- **Hosting:** On-prem, [server-namn/IP]

### URLs
- **Exchange Admin Center:** https://exchange.yourdomain.se/ecp
- **OWA:** https://outlook.yourdomain.se
- **EWS endpoint:** https://exchange.yourdomain.se/EWS/Exchange.asmx

### Integration
**API:** Exchange Web Services (EWS) ✅
- **Beslut:** EWS (Exchange on-prem, Graph API ej tillgängligt)
- **Dokumentation:** https://learn.microsoft.com/en-us/exchange/client-developer/web-service-reference/web-services-reference-for-exchange
- **Auth:** Basic auth eller OAuth
- **C# Library:** Microsoft.Exchange.WebServices (EWS Managed API)
  
- **Alternativ 2:** Microsoft Graph API (om Exchange Online eller hybrid)
  - **Dokumentation:** https://learn.microsoft.com/en-us/graph/api/resources/calendar
  - **Auth:** OAuth 2.0
  - **Base URL:** `https://graph.microsoft.com/v1.0`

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

### Outlook Add-in ✅
**Beslut:** Office Add-in (centralt deployad)
- **Typ:** Office Add-in (Manifest v1.1 eller v3)
- **Deployment:** Centralt via Microsoft 365 admin center eller on-prem deployment
- **Manifest URL:** [Kommer konfigureras i PoC 4]
- **Functionality:** "Nytt Snacka Meet-möte" knapp i Outlook ribbon
- **Dokumentation:** https://learn.microsoft.com/en-us/office/dev/add-ins/

### Rate Limits
- EWS: Throttling policies (varierar)
- Graph API: ~10,000 requests/10 min per app

### Kontaktperson
- **Namn:** [TBD]
- **Roll:** Exchange-admin
- **Email:** [TBD]
- **Telefon:** [TBD]

### Status
- [x] System identifierat
- [ ] API-metod bestämd (EWS vs Graph)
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
- **OIDC Discovery:** https://adfs.yourdomain.se/adfs/.well-known/openid-configuration
- **Authorization endpoint:** https://adfs.yourdomain.se/adfs/oauth2/authorize
- **Token endpoint:** https://adfs.yourdomain.se/adfs/oauth2/token
- **UserInfo endpoint:** https://adfs.yourdomain.se/adfs/oauth2/userinfo

### Integration
**OpenID Connect (OIDC):**
- **Protocol:** OAuth 2.0 + OpenID Connect
- **Token format:** JWT (JSON Web Tokens)
- **Flow:** Authorization Code Flow
- **Scopes:** openid, profile, email

**Application Group i AD FS:**
```powershell
# Application Group: "Snacka"
# ├── Server Application: "Snacka-RocketChat"
# │   ├── Client ID: snacka-rocketchat
# │   ├── Client Secret: [genereras]
# │   └── Redirect URI: https://snacka.yourdomain.se/_oauth/adfs
# └── Web API: "Snacka-API"
#     ├── Identifier: snacka-api
#     └── Scopes: openid, profile, email
```

**Claims/Attribut som issuas:**
```json
{
  "sub": "unique-user-id",
  "preferred_username": "sAMAccountName from AD",
  "email": "mail from AD",
  "name": "displayName from AD",
  "groups": ["memberOf from AD"]
}
```

**Claim mappings i AD FS:**
```
AD Attribute          →  OIDC Claim
──────────────────────────────────────
mail                  →  email
displayName           →  name
sAMAccountName        →  preferred_username
objectGUID            →  sub
memberOf              →  groups
```

### Credentials
- **Application Group:** Snacka
- **Client ID (Rocket.Chat):** snacka-rocketchat
- **Client Secret:** [Lagras i secrets management]
- **API Audience:** snacka-api

### JWT Token exempel
```json
{
  "aud": "snacka-api",
  "iss": "https://adfs.yourdomain.se",
  "iat": 1707663600,
  "exp": 1707667200,
  "sub": "john.doe@yourdomain.se",
  "preferred_username": "john.doe",
  "email": "john.doe@yourdomain.se",
  "name": "John Doe",
  "groups": [
    "CN=Snacka-Users,OU=Groups,DC=yourdomain,DC=se",
    "CN=Meeting-Moderators,OU=Groups,DC=yourdomain,DC=se"
  ]
}
```

### .NET Integration
```csharp
// JWT Bearer authentication i alla API services
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://adfs.yourdomain.se";
        options.Audience = "snacka-api";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true
        };
    });
```

### Kontaktperson
- **Namn:** [TBD]
- **Roll:** AD FS-admin / Identity team
- **Email:** [TBD]
- **Telefon:** [TBD]

### Status
- [x] System identifierat
- [x] OIDC valt som protokoll (ADR-003)
- [ ] Application Group skapad i AD FS
- [ ] Client ID/Secret genererade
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
