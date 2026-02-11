# Policy och regelverk

> Styrande principer och regler för användning, integrationer och drift av Snacka-ekosystemet

**Senast uppdaterad:** 2025-02-11  
**Status:** 🟡 Utkast (fastställs före produktion)

---

## Syfte

Detta dokument definierar styrande principer och regler för användning, integrationer och drift av Snacka, Snacka Meet och Exchange, med fokus på myndighetsmiljö och sömlös användarupplevelse.

Policyn säkerställer:
- **Säkerhet** - Skydd av känslig information
- **Spårbarhet** - Möjlighet att följa händelser
- **Enhetlighet** - Samma upplevelse för alla användare
- **Compliance** - Följer myndighetsregelverk

---

## 1. Mötespolicy

### 1.1 Standardinställningar

Alla möten skapas med följande standardinställningar:

| Inställning | Standard | Justeras av | Syfte |
|-------------|----------|-------------|-------|
| **Inspelning** | AV | Central policy | Sekretess, GDPR |
| **Väntrum** | PÅ för externa | Central policy | Säkerhet |
| **Mikrofon** | Mute on entry | Användare | Undvik störningar |
| **Kamera** | AV on entry | Användare | Undvik störningar |
| **Automatisk kanal** | EN kanal per möte | Admin kan ändra | Kontext och historik |
| **Kanal-arkivering** | Auto efter 30 dagar | Central policy | Håll Snacka rent |

**Motivering:**
- Standardinställningar ska vara säkra och följer "secure by default"
- Användare kan justera under möte (t.ex. slå på kamera)
- Centrala policies kan inte åsidosättas av användare

---

### 1.2 Externa deltagare

#### Tillåtna domäner
- Endast godkända domäner får ansluta till möten
- **Whitelist approach:** Admin underhåller lista över godkända domäner
- Exempel godkända: `government.se`, `partnerdomain.com`

#### Gästanvändare
- Gästanvändare identifieras med attribut via IdP (AD FS)
- Begränsad åtkomst:
  - Kan INTE skapa möten
  - Kan INTE se hela Snacka-organisationen
  - Kan INTE ladda ner filer (om policy säger nej)
- Skapas dynamiskt vid mötesstart
- Raderas automatiskt efter möte (om engångs-gäst)

#### Loggning
- **Obligatorisk loggning** av alla externa deltagare:
  - Email
  - Domän
  - Anslutningstid
  - Frånkopplingstid
  - Mötes-ID
- Loggar sparas i 2 år (myndighetsregelverk)

---

### 1.3 Kanaler per möte

#### Standard-beteende
- **Ett möte = en kanal** (default)
- Kanalen skapas automatiskt vid mötesbokade
- Kanal-namn: "Möte: [mötestittel] - [datum]"
- Synlighet: Privat (endast inbjudna deltagare)

#### Alternativt beteende (admin-val)
- **Återanvänd befintlig kanal**
  - Admin kan konfigurera per team/avdelning
  - Exempel: "Alla Standup-möten → #team-standup"
  - Kräver mapping-regler i konfiguration

#### Arkivering
- Kanaler arkiveras automatiskt 30 dagar efter möte
- Arkiverade kanaler är read-only men sökbara
- Permanent radering: Aldrig (compliance-krav)

---

## 2. Identitet och åtkomst

### 2.1 Roller och behörigheter

#### Standardanvändare
**Kan:**
- Skapa möten
- Delta i möten
- Chatta i kanaler
- Dela filer (enligt policy)

**Kan INTE:**
- Ändra centrala inställningar
- Se loggar
- Radera andras meddelanden
- Bjuda in externa utan godkännande

---

#### Mötesägare
**Kan (utöver standardanvändare):**
- Låsa möte (inga fler får ansluta)
- Avsluta möte för alla
- Kicka deltagare
- Starta/stoppa inspelning (om policy tillåter)
- Se deltagarlista i realtid
- Hantera väntrum (släppa in/neka)

**Automatisk assignment:**
- Den som skapar mötet blir mötesägare
- I schemalagda möten: organisatören i Outlook

---

#### Admin
**Kan (utöver allt ovan):**
- Ändra centrala policies
- Se alla loggar
- Hantera användare och grupper
- Konfigurera integration
- Radera möten/kanaler
- Se statistik och rapporter

**Kräver:**
- AD-grupp: `Snacka-Admins`
- MFA (multi-factor authentication)
- Auditloggning av alla admin-actions

---

### 2.2 SSO och autentisering

#### Krav
- **Obligatorisk SSO** via AD FS (OpenID Connect)
- Ingen lokal användarkatalog är auktoritativ
- **MFA krävs för:**
  - Alla admin-konton
  - Externa deltagare (om möjligt)

#### Attribut som delas från AD FS
```json
{
  "sub": "user-unique-id",
  "email": "user@domain.se",
  "name": "Full Name",
  "preferred_username": "username",
  "groups": ["Snacka-Users", "Meeting-Moderators", "Snacka-Admins"]
}
```

#### Session-hantering
- **Session timeout:** 8 timmar inaktivitet
- **Refresh tokens:** 30 dagar
- **Re-authentication:** Krävs för admin-actions

---

### 2.3 Gästanvändare

#### Typer av gäster
1. **Engångs-gäst** (enstaka möte)
   - Skapas vid mötesinbjudan
   - Raderas efter möte
   - Begränsad åtkomst

2. **Återkommande gäst** (partner, konsult)
   - Skapas manuellt av admin
   - Längre livslängd (30-90 dagar)
   - Något bredare åtkomst

#### Begränsningar
- Kan INTE se organisationsstruktur
- Kan INTE söka efter användare
- Kan INTE skapa kanaler
- Kan INTE ladda ner filer (default)

---

## 3. Loggning och spårbarhet

### 3.1 Vad loggas

#### Mötes-events
```
Event                     Data som loggas
─────────────────────────────────────────────────────
Möte skapat               Mötes-ID, skapare, tid, deltagare
Möte startat              Mötes-ID, start-tid, första deltagare
Deltagare ansluten        Mötes-ID, user-ID, tid
Deltagare frånkopplad     Mötes-ID, user-ID, tid, duration
Inspelning startad        Mötes-ID, user-ID (vem startade), tid
Inspelning stoppad        Mötes-ID, duration, file-ID
Möte avslutat             Mötes-ID, slut-tid, total duration, antal deltagare
```

#### System-events
- API-calls (rate limiting, errors)
- Autentisering (lyckad/misslyckad)
- Admin-actions (alla)
- Policy-ändringar

#### PII-hantering
**Loggas ALDRIG:**
- Fullständigt namn i klartext (använd user-ID)
- Personnummer
- Mötesinnehåll (vad som sägs)
- Chatt-innehåll (vad som skrivs)

**Loggas:**
- User-ID (t.ex. `john.doe@domain.se`)
- Tidsstämplar
- Mötes-ID
- System-events

---

### 3.2 Korrelations-ID

**Varje möte får unikt ID:**
```
Format: snacka-{timestamp}-{random}
Exempel: snacka-20250211-a7b3c2d1
```

**Kopplingar:**
```
Mötes-ID → Jitsi Room ID
Mötes-ID → Rocket.Chat Channel ID
Mötes-ID → Exchange Calendar Event ID
Mötes-ID → User IDs (alla deltagare)
```

**Fördelar:**
- Ett ID räcker för full felsökning
- Tydlig kedja mellan system
- Support kan hitta allt relaterat

---

### 3.3 Retention policy

| Data-typ | Retention | Radering |
|----------|-----------|----------|
| Mötes-loggar | 2 år | Automatisk |
| System-loggar | 1 år | Automatisk |
| Admin-loggar | 5 år | Manuell (compliance) |
| Chatt-historik | Permanent | Aldrig (arkiv efter 2 år) |
| Inspelningar | 90 dagar | Automatisk (om ej arkiverad) |
| Användarprofiler | Permanent | Vid avslutad anställning + 1 år |

---

## 4. Support och felhantering

### 4.1 Eskalering

#### Nivå 1: Automatisk
**Händelse:** Misslyckad mötesbokning
**Action:**
- Varning i Snacka till användare
- Notifiering till admin-kanal
- Automatisk retry (3 försök)

---

#### Nivå 2: Support
**Händelse:** Problem med notifieringar
**Action:**
- Loggning av event
- Alert till supportteam
- Ticket skapas automatiskt

---

#### Nivå 3: Kritisk
**Händelse:** Möte kan inte startas
**Action:**
- Omedelbar eskalering till on-call
- SMS/email till admin
- Fallback-lösning aktiveras

---

### 4.2 Support-verktyg

#### Korrelations-ID lookup
Support kan söka på mötes-ID och få:
- Alla deltagare
- Start/stopp-tid
- Eventuella errors
- System-loggarna
- Koppling till Exchange event

#### Checklista per system
Se [runbooks/](../07-operations/runbooks/) för detaljerade troubleshooting-guider.

**Exempel-flöde:**
```
Problem: "Möte startar inte"
1. Hämta mötes-ID från användare
2. Sök i loggar → Hitta error
3. Error: "Jitsi room creation failed"
4. Kör runbook: jitsi-room-creation-failed.md
5. Fix: Restart Jitsi Videobridge
6. Verify: Skapa test-möte
7. Close ticket
```

---

## 5. Inspelning och lagring

### 5.1 Inspelnings-policy

#### När inspelning tillåts
- **Interna möten:** Admin bestämmer default (ON/OFF)
- **Externa möten:** Alltid OFF (GDPR)
- **Godkännande krävs:** Alla deltagare måste informeras

#### Hur det fungerar
1. Mötesägare klickar "Starta inspelning"
2. Alla deltagare ser banner: "🔴 Inspelning pågår"
3. Inspelning lagras på Jitsi-server
4. Efter möte: Fil flyttas till arkiv
5. Länk postas i Snacka-kanal

#### GDPR-compliance
- **Informerat samtycke:** Banner visar att inspelning pågår
- **Möjlighet att neka:** Deltagare kan lämna möte
- **Rätt till radering:** Användare kan begära radering av inspelning

---

### 5.2 Lagring

#### Inspelningar
- **Plats:** On-prem filserver (ej Jitsi-server)
- **Format:** MP4 (video) eller M4A (audio-only)
- **Retention:** 90 dagar (sedan automatisk radering)
- **Arkivering:** Admin kan markera för långtidslagring

#### Chatt-historik
- **Plats:** PostgreSQL databas
- **Retention:** Permanent (arkiveras efter 2 år)
- **Backup:** Daglig backup, 30 dagars retention

---

## 6. Säkerhet och compliance

### 6.1 Säkerhetskrav

#### Kryptering
- **I transit:** TLS 1.2+ för all kommunikation
- **I vila:** PostgreSQL krypterad
- **JWT tokens:** Signerade med RS256

#### Secrets management
- API keys lagras i Kubernetes Secrets
- Aldrig i kod eller config-filer
- Rotation var 90:e dag

#### Penetration testing
- Årlig extern pentest
- Kontinuerlig sårbarhetsscanning
- Security audit före varje major release

---

### 6.2 GDPR

#### Personuppgifter som lagras
- Namn, email, user-ID
- Mötes-deltagande (tidsstämplar)
- Chatt-meddelanden
- Inspelningar (om aktiverat)

#### Användarrättigheter
- **Rätt till tillgång:** Export av all användardata
- **Rätt till radering:** Radering vid uppsägning + 1 år
- **Rätt till rättelse:** Användare kan uppdatera profil

#### Data processors
- Rocket.Chat (self-hosted, vi är controller)
- Jitsi (self-hosted, vi är controller)
- Exchange (Microsoft, data processor agreement)

---

## 7. Policy-ändringar

### 7.1 Process för ändringar

1. **Förslag:** Admin eller IT-säkerhet föreslår ändring
2. **Review:** Security & Compliance granskar
3. **Godkännande:** IT Director godkänner
4. **Kommunikation:** Användare informeras 2 veckor före
5. **Implementation:** Ändring rullas ut
6. **Uppföljning:** Utvärdering efter 1 månad

### 7.2 Notifiering vid ändringar

**Major changes** (påverkar användare):
- Email till alla användare
- Notifiering i Snacka
- Update på intranät

**Minor changes** (backend/config):
- Notifiering i admin-kanal
- Update i dokumentation

---

## 8. Ansvar och roller

| Policy-område | Ansvarig | Godkännare |
|---------------|----------|------------|
| Mötespolicy | IT Manager | IT Director |
| Säkerhet | IT Security | CISO |
| GDPR | DPO (dataskyddsombud) | Legal |
| Inspelning | IT Manager | Legal + DPO |
| Loggning | IT Ops | IT Security |
| Support | Support Manager | IT Director |

---

## Appendix: Policy-konfiguration

### Konfigurationsfil (exempel)
```yaml
# meetings-policy.yaml
meetings:
  recording:
    default: false
    allowed_for_admins: true
    storage_retention_days: 90
  
  waiting_room:
    enabled_for_external: true
    enabled_for_internal: false
  
  channels:
    create_per_meeting: true
    archive_after_days: 30
  
  external_participants:
    allowed_domains:
      - government.se
      - approved-partner.com
    require_approval: true
    logging: mandatory

identity:
  sso_required: true
  mfa_for_admins: true
  session_timeout_hours: 8

logging:
  retention:
    meetings: 730  # 2 years
    system: 365    # 1 year
    admin: 1825    # 5 years
```

---

*Senast uppdaterad: 2025-02-11*

**Status:** Utkast - ska godkännas av IT Director före produktion
