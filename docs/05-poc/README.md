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
| 1 | AD FS → Rocket.Chat OIDC | ⏳ Ej startad | 🔴 Kritisk | 2-3 dagar | TBD |
| 2 | Rocket.Chat → Jitsi JWT | ⏳ Ej startad | 🔴 Kritisk | 2-3 dagar | TBD |
| 3 | Jitsi Webhooks | ⏳ Ej startad | 🔴 Kritisk | 1-2 dagar | TBD |
| 4 | Outlook → Exchange API | ⏳ Ej startad | 🔴 Kritisk | 3-4 dagar | TBD |
| 5 | Load testing 5000 möten/dag | ⏳ Ej startad | 🟡 Viktig | 2-3 dagar | TBD |

**GO/NO-GO beslut:** Alla kritiska PoCs måste vara godkända innan vi startar utveckling.

---

## PoC-001: AD FS → Rocket.Chat OIDC

**Syfte:** Validera att användare kan logga in i Rocket.Chat med AD-konton via OpenID Connect (OIDC)

**Omfattning:**
1. Konfigurera AD FS Application Group för Rocket.Chat
2. Konfigurera Custom OAuth (OIDC) i Rocket.Chat
3. Testa inloggning med AD-användare
4. Verifiera JWT token claims:
   - Email (email)
   - Namn (name)
   - Username (preferred_username)
   - Grupper (groups)
   - User ID (sub)

**Framgångskriterier:**
- [ ] AD FS Application Group skapad och konfigurerad
- [ ] Rocket.Chat Custom OAuth konfigurerad
- [ ] Användare kan logga in med AD-konto
- [ ] JWT token innehåller korrekta claims
- [ ] Email visas korrekt i Rocket.Chat-profil
- [ ] Användarnamn sätts automatiskt från AD
- [ ] Grupper mappas korrekt (Snacka-Users, Meeting-Moderators)

**Tekniska anteckningar:**

**AD FS PowerShell-kommandon:**
```powershell
# 1. Skapa Application Group
Add-AdfsApplicationGroup -Name "Snacka" -Description "Rocket.Chat och integrationslager"

# 2. Lägg till Server Application (Rocket.Chat)
Add-AdfsServerApplication `
    -ApplicationGroupIdentifier "Snacka" `
    -Name "Snacka-RocketChat" `
    -RedirectUri "https://snacka.yourdomain.se/_oauth/adfs" `
    -Identifier "snacka-rocketchat" `
    -GenerateClientSecret

# Spara Client Secret som visas!

# 3. Lägg till Web API (för token validation)
Add-AdfsWebApiApplication `
    -ApplicationGroupIdentifier "Snacka" `
    -Name "Snacka-API" `
    -Identifier "snacka-api"

# 4. Konfigurera claims för Web API
$transformrule = @"
@RuleTemplate = "LdapClaims"
@RuleName = "Get AD Attributes"
c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname"]
 => issue(store = "Active Directory", 
    types = ("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress",
             "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
             "preferred_username",
             "groups"), 
    query = ";mail,displayName,sAMAccountName,memberOf;{0}", 
    param = c.Value);
"@

Set-AdfsWebApiApplication `
    -TargetIdentifier "snacka-api" `
    -IssuanceTransformRules $transformrule

# 5. Bevilja permissions
Grant-AdfsApplicationPermission `
    -ClientRoleIdentifier "snacka-rocketchat" `
    -ServerRoleIdentifier "snacka-api" `
    -ScopeNames "openid","profile","email"
```

**Rocket.Chat konfiguration:**
```javascript
// Administration → Settings → OAuth → Custom OAuth
{
  "Enable": true,
  "URL": "https://adfs.yourdomain.se",
  "Token Path": "/adfs/oauth2/token",
  "Token Sent Via": "Header",
  "Identity Token Sent Via": "Header",
  "Identity Path": "/adfs/oauth2/userinfo",
  "Authorize Path": "/adfs/oauth2/authorize",
  "Scope": "openid profile email",
  "Param Name for access token": "access_token",
  "Id": "adfs",
  "Button Text": "Logga in med AD",
  "Button Color": "#1d75b8",
  "Client ID": "snacka-rocketchat",
  "Client Secret": "[från AD FS]",
  "Login Style": "redirect",
  "Key Field": "sub",
  "Username Field": "preferred_username",
  "Email Field": "email",
  "Name Field": "name",
  "Roles/Groups Field Name": "groups",
  "Merge Roles from SSO": true
}
```

**Förväntat JWT token payload:**
```json
{
  "sub": "john.doe@yourdomain.se",
  "preferred_username": "john.doe",
  "email": "john.doe@yourdomain.se",
  "name": "John Doe",
  "groups": ["CN=Snacka-Users,OU=Groups,DC=yourdomain,DC=se"],
  "iss": "https://adfs.yourdomain.se",
  "aud": "snacka-api",
  "exp": 1707667200,
  "iat": 1707663600,
  "auth_time": 1707663600
}
```

**Test-steg:**
1. Öppna Rocket.Chat i inkognito-läge
2. Klicka "Logga in med AD"
3. Logga in med test-användare (john.doe@yourdomain.se)
4. Verifiera att redirect tillbaka till Rocket.Chat fungerar
5. Verifiera användarnamn och email i profil
6. Kontrollera JWT token i browser DevTools (Network tab)

**Risker:**
- AD FS Application Group-konfiguration komplex
- Claim mappings blir fel
- Redirect URI mismatch

**Fallback:**
- Justera claim mappings i AD FS
- Verifiera redirect URI exakt match
- Kontrollera Client ID/Secret

**Se:** [poc-001-adfs-saml.md](poc-001-adfs-saml.md) för fullständig rapport

---

## PoC-002: Rocket.Chat → Jitsi JWT

**Syfte:** Validera att vi kan generera JWT-tokens för Jitsi-möten med korrekt användaridentitet från OIDC

**Omfattning:**
1. Skapa JWT-token generation i integrationslager (.NET)
2. Konfigurera Jitsi för JWT-validering
3. Testa att möte kan skapas med token innehållande användarinfo från OIDC
4. Verifiera att moderator-claim fungerar baserat på AD-grupper

**Framgångskriterier:**
- [ ] JWT signing key genererad och konfigurerad i Jitsi
- [ ] Integrationslager kan generera JWT med rätt claims
- [ ] JWT innehåller användaridentitet från OIDC (sub, email, name)
- [ ] Jitsi accepterar JWT och skapar möte
- [ ] Användare kan gå med i möte med genererad JWT
- [ ] Moderator-rättigheter fungerar baserat på AD-grupper (Meeting-Moderators)
- [ ] Token expiry hanteras korrekt (default 1 timme)

**Tekniska anteckningar:**

**JWT Token struktur för Jitsi:**
```json
{
  "context": {
    "user": {
      "id": "john.doe@yourdomain.se",     // från OIDC 'sub' claim
      "name": "John Doe",                   // från OIDC 'name' claim
      "email": "john.doe@yourdomain.se",   // från OIDC 'email' claim
      "moderator": true                     // om AD-grupp 'Meeting-Moderators'
    }
  },
  "room": "meeting-abc-123",                // mötes-ID vi skapar
  "iss": "snacka",                          // vår issuer
  "aud": "jitsi",                           // jitsi audience
  "sub": "snacka.yourdomain.se",            // vår domain
  "exp": 1707667200,                        // expiry (nu + 1h)
  "iat": 1707663600                         // issued at (nu)
}
```

**.NET JWT Generation:**
```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.IdentityModel.Tokens;

public class JitsiTokenService
{
    private readonly string _jitsiSecret; // från config/secrets
    
    public string GenerateToken(ClaimsPrincipal user, string meetingId)
    {
        // Hämta användarinfo från OIDC claims
        var userId = user.FindFirst("sub")?.Value;
        var name = user.FindFirst("name")?.Value;
        var email = user.FindFirst("email")?.Value;
        var groups = user.FindAll("groups").Select(c => c.Value);
        
        // Är användare moderator?
        var isModerator = groups.Any(g => 
            g.Contains("Meeting-Moderators"));
        
        var claims = new[]
        {
            new Claim("context", JsonSerializer.Serialize(new
            {
                user = new
                {
                    id = userId,
                    name = name,
                    email = email,
                    moderator = isModerator
                }
            })),
            new Claim("room", meetingId),
            new Claim("sub", "snacka.yourdomain.se")
        };
        
        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_jitsiSecret));
        var creds = new SigningCredentials(
            key, SecurityAlgorithms.HmacSha256);
        
        var token = new JwtSecurityToken(
            issuer: "snacka",
            audience: "jitsi",
            claims: claims,
            expires: DateTime.UtcNow.AddHours(1),
            signingCredentials: creds
        );
        
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

**Jitsi konfiguration (prosody):**
```lua
-- /etc/prosody/conf.avail/meet.yourdomain.se.cfg.lua
VirtualHost "meet.yourdomain.se"
    authentication = "token"
    app_id = "snacka"
    app_secret = "[samma secret som i .NET]"
    allow_empty_token = false
```

**Test-flöde:**
```
1. Användare autentiserad via OIDC i Rocket.Chat
2. Användare klickar /meet eller bokar möte
3. Integrationslager får request med OIDC access token
4. Extrahera claims från OIDC token (sub, name, email, groups)
5. Generera Jitsi JWT med användarinfo
6. Returnera Jitsi meeting URL + JWT
7. Användare öppnar URL
8. Jitsi validerar JWT
9. Användare kommer in i möte med korrekt namn och moderator-status
```

**Risker:**
- JWT signing key management komplex
- Moderator-claim mappning från AD-grupper
- Token expiry-hantering
- Clock skew mellan system

**Mitigering:**
- Lagra JWT secret i Kubernetes secrets / Key Vault
- Testa gruppbaserad moderator-logik noggrant
- Implementera clock skew tolerance (5 min)
- Loggning vid JWT generation/validation failures

**Fallback:**
- Om JWT-generation misslyckas: Fallback till gästläge i Jitsi (mindre säkert)
- Manuell moderator-assignment som backup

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
