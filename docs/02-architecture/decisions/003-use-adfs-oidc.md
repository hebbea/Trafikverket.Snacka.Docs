# ADR-003: Use OIDC with AD FS for Authentication

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, teamet  
**Teknisk lead:** Andreas Hebert

## Kontext och problem

Vi behöver välja autentiseringsprotokoll för integration mellan AD FS och Rocket.Chat (Snacka), samt för API-autentisering i integrationslager.

Krav:
- Användare ska kunna logga in i Rocket.Chat med AD-konton
- API-anrop mellan services ska autentiseras
- Enkelt att implementera och underhålla
- Fungerar med vår AD FS-installation (Windows Server 2022)

## Beslut

Vi väljer **OpenID Connect (OIDC)** som autentiseringsprotokoll.

## Alternativ som övervägdes

### 1. OIDC (OpenID Connect)
**Fördelar:**
- Modern standard (2014), bygger på OAuth 2.0
- JSON-baserat (enklare än XML)
- JWT tokens native - perfekt för microservices
- Excellent .NET support via Microsoft.AspNetCore.Authentication.JwtBearer
- Enklare att debugga (JSON vs XML)
- Mindre kod att skriva och underhålla
- Native för REST APIs

**Nackdelar:**
- Kräver AD FS 2016+ (vi har 2022 ✅)

**Varför vald:** Modernare, enklare, passar vår microservices-arkitektur perfekt

---

### 2. SAML 2.0
**Fördelar:**
- Beprövat enterprise-protokoll
- Stöds av alla AD FS-versioner
- Rocket.Chat har utmärkt SAML-support

**Nackdelar:**
- XML-baserat (mer verbose och komplex)
- Kräver SAML→JWT konvertering för API-användning
- Svårare att debugga
- Mer konfiguration krävs
- Äldre standard (2005)

**Varför inte vald:** Onödigt komplext när vi har AD FS 2022

## Konsekvenser

### Positiva
- ✅ **JWT tokens native** - Används direkt i alla API-anrop
- ✅ **Enklare kod** - Microsoft.AspNetCore.Authentication.JwtBearer hanterar allt
- ✅ **Bättre DevEx** - JSON är lättare att läsa och debugga än XML
- ✅ **Färre dependencies** - Ingen SAML-parsing library behövs
- ✅ **Snabbare development** - Mindre boilerplate code
- ✅ **Modern stack** - OIDC är standard för microservices
- ✅ **Fungerar med AD FS 2022** - Full support

### Negativa
- ⚠️ Team måste lära sig OIDC (men enklare än SAML)
- ⚠️ Kräver konfiguration i AD FS (Application Group)

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| Team inte bekant med OIDC | Dokumentation + PoC 1 som lärande |
| AD FS-konfiguration komplex | Steg-för-steg guide i PoC |
| Token expiry-hantering | Implementera refresh tokens från start |

## Tekniska detaljer

### OIDC Flow
```
1. Användare klickar "Logga in" i Rocket.Chat
2. Redirect till AD FS /authorize endpoint
3. Användare loggar in med AD-credentials
4. AD FS redirectar tillbaka med authorization code
5. Rocket.Chat exchangar code mot tokens:
   - ID Token (användaridentitet)
   - Access Token (för API-åtkomst)
6. Tokens är JWT-format
7. Rocket.Chat validerar ID token, skapar session
8. Access token används för API-anrop
```

### JWT Token exempel
```json
{
  "sub": "john.doe@yourdomain.se",
  "preferred_username": "john.doe",
  "email": "john.doe@yourdomain.se",
  "name": "John Doe",
  "groups": ["Snacka-Users", "Meeting-Moderators"],
  "iss": "https://adfs.yourdomain.se",
  "aud": "snacka-client-id",
  "exp": 1707667200,
  "iat": 1707663600
}
```

### .NET Integration
```csharp
// Program.cs - Alla API services
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://adfs.yourdomain.se";
        options.Audience = "snacka-api";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ClockSkew = TimeSpan.FromMinutes(5)
        };
    });

// Usage in controllers
[Authorize]
public class MeetingsController : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> CreateMeeting()
    {
        var userId = User.FindFirst("sub")?.Value;
        var email = User.FindFirst("email")?.Value;
        var isModerator = User.FindAll("groups")
            .Any(c => c.Value == "Meeting-Moderators");
    }
}
```

### Rocket.Chat konfiguration
```javascript
// Custom OAuth provider
{
  "Enable": true,
  "URL": "https://adfs.yourdomain.se",
  "Token Path": "/adfs/oauth2/token",
  "Identity Path": "/adfs/oauth2/userinfo",
  "Authorize Path": "/adfs/oauth2/authorize",
  "Scope": "openid profile email",
  "Client ID": "snacka-rocketchat",
  "Client Secret": "[från AD FS]",
  "Button Text": "Logga in med AD",
  "Username Field": "preferred_username",
  "Email Field": "email",
  "Name Field": "name"
}
```

### AD FS konfiguration
```powershell
# Application Group skapas i AD FS
# 1. Server Application (för Rocket.Chat)
#    - Redirect URI: https://snacka.yourdomain.se/_oauth/adfs
#    - Client ID + Secret genereras
#
# 2. Web API (för token validation)
#    - Identifier: snacka-api
#    - Issue claims: email, name, groups
```

## Implementationsplan

### PoC-001: Validera OIDC-integration
1. Konfigurera AD FS Application Group
2. Konfigurera Rocket.Chat Custom OAuth
3. Testa inloggning
4. Verifiera JWT claims
**Tid:** 2-3 dagar

### Sprint 1: Implementera i alla services
1. Lägg till JWT-validering i alla API services
2. Implementera refresh token-hantering
3. Konfigurera CORS för OIDC flows
**Tid:** Del av Foundation sprint

## Länkar

- [OpenID Connect specification](https://openid.net/specs/openid-connect-core-1_0.html)
- [Microsoft OIDC with AD FS](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/development/ad-fs-openid-connect-oauth-concepts)
- [ASP.NET Core JWT Bearer](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/jwt-authn)
- [Rocket.Chat OAuth documentation](https://docs.rocket.chat/use-rocket.chat/workspace-administration/settings/oauth)

---

*Senast uppdaterad: 2025-02-11*
