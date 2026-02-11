# Ändringslogg - OIDC-uppdatering

**Datum:** 2025-02-11  
**Ändring:** Uppdaterat från SAML till OIDC baserat på Windows Server 2022

---

## Uppdaterade filer

### ✅ Nya filer
1. **docs/02-architecture/decisions/003-use-adfs-oidc.md**
   - Komplett ADR för OIDC-beslutet
   - Jämförelse OIDC vs SAML
   - Tekniska detaljer och kodexempel
   - .NET integration-guide

### ✅ Uppdaterade filer

2. **docs/05-poc/README.md**
   - PoC-001: Ändrad från SAML till OIDC
   - Detaljerade PowerShell-kommandon för AD FS Application Group
   - Rocket.Chat Custom OAuth konfiguration
   - JWT token-exempel
   - PoC-002: Uppdaterad för OIDC-kontext med .NET-kodexempel

3. **docs/03-integration/systems.md**
   - AD FS-sektion helt omskriven för OIDC
   - Lagt till OIDC endpoints
   - JWT token-struktur dokumenterad
   - .NET authentication-kod
   - Claim mappings från AD till OIDC

4. **docs/02-architecture/overview.md**
   - Säkerhetssektion uppdaterad
   - OIDC flöde dokumenterat
   - JWT claims-struktur
   - ADR-lista uppdaterad (inkluderar ADR-003)

5. **CHECKLIST.md**
   - ADR-003 markerad som klar ✅

---

## Vad som ändrats

### Från SAML 2.0 till OpenID Connect (OIDC)

**Tidigare:**
- SAML 2.0 som autentiseringsprotokoll
- XML-baserade assertions
- Relying Party Trust i AD FS
- Komplex claim mapping

**Nu:**
- OpenID Connect (OIDC) som autentiseringsprotokoll
- JSON-baserade JWT tokens
- Application Group i AD FS
- Enklare claim mapping
- Native för microservices

---

## Tekniska förändringar

### AD FS-konfiguration
**Från:**
```
Relying Party Trust
├── SAML endpoint
└── Claim transformation rules (XML)
```

**Till:**
```
Application Group: "Snacka"
├── Server Application: "Snacka-RocketChat"
│   ├── Client ID: snacka-rocketchat
│   ├── Client Secret: [genereras]
│   └── Redirect URI: https://snacka.yourdomain.se/_oauth/adfs
└── Web API: "Snacka-API"
    └── Scopes: openid, profile, email
```

### Rocket.Chat-konfiguration
**Från:**
- SAML settings
- XML certificate handling
- Custom cert/private key

**Till:**
- Custom OAuth (OIDC)
- Client ID/Secret
- JSON-baserad konfiguration

### Token-format
**Från:** SAML Assertion (XML)
```xml
<saml:Assertion>
  <saml:AttributeStatement>
    <saml:Attribute Name="email">
      <saml:AttributeValue>user@domain.se</saml:AttributeValue>
    </saml:Attribute>
  </saml:AttributeStatement>
</saml:Assertion>
```

**Till:** JWT Token (JSON)
```json
{
  "sub": "user@domain.se",
  "email": "user@domain.se",
  "name": "Full Name",
  "groups": ["Snacka-Users"],
  "exp": 1707667200
}
```

---

## PoC-påverkan

### PoC-001: AD FS → Rocket.Chat
**Tidigare scope:**
- Konfigurera SAML Relying Party Trust
- XML claim rules
- Certificate management

**Nytt scope:**
- Konfigurera OIDC Application Group
- JSON claim mapping
- Client ID/Secret generation
- JWT token validation

**Tidsåtgång:** Fortfarande 2-3 dagar

### PoC-002: JWT generation för Jitsi
**Påverkan:**
- Nu genereras JWT från OIDC claims direkt
- .NET kod istället för Rocket.Chat-app
- Tydligare separation of concerns

---

## Fördelar med ändringen

1. ✅ **Enklare för utvecklare** - JSON istället för XML
2. ✅ **Modern stack** - OIDC är standard för microservices
3. ✅ **Mindre kod** - Native JWT-stöd i .NET
4. ✅ **Bättre debugging** - JWT är läsbart i devtools
5. ✅ **Konsistent** - Samma token-format överallt (JWT)
6. ✅ **Passar Windows Server 2022** - Fullt OIDC-stöd

---

## Nästa steg

1. **Genomför PoC-001** med nya OIDC-instruktioner
2. **Skapa Application Group** i AD FS enligt guide
3. **Konfigurera Rocket.Chat** med Custom OAuth
4. **Validera JWT tokens** innehåller rätt claims
5. **Testa grupp-mappning** (Meeting-Moderators)

---

## Dokumentation att läsa

1. `docs/02-architecture/decisions/003-use-adfs-oidc.md` - Beslutsdokumentation
2. `docs/05-poc/README.md` - PoC-001 och PoC-002 instruktioner
3. `docs/03-integration/systems.md` - AD FS OIDC-konfiguration

---

*Genererad: 2025-02-11*
