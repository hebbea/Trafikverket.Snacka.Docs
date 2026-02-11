# Användarupplevelse och UX-resa

> Detaljerad beskrivning av användarupplevelsen i Snacka-ekosystemet

**Senast uppdaterad:** 2025-02-11

---

## Vision

> **Snacka är den naturliga samarbetsytan där chatt, möten och kalender hänger ihop utan friktion.**

Användaren ska:
- Inte behöva veta vilket system som gör vad
- Inte tänka på var möten skapas eller var länkar kommer ifrån
- Uppleva att allt sker i rätt kontext automatiskt

---

## Ledord för upplevelsen

- **Sömlöst** – inga manuella kopplingar
- **Kontextbaserat** – rätt information på rätt plats
- **Förutsägbart** – samma beteende varje gång
- **Tryggt** – tydlig identitet, spårbarhet och policy

---

## Primära användarroller

### Medarbetare (standardanvändare)
**Behov:**
- Chattar dagligen i Snacka
- Bokar och deltar i möten via Outlook
- Vill starta möten snabbt
- Vill slippa administration

**Vårt löfte:**
- Möten startar inom sekunder
- Ingen konfiguration behövs
- Allt fungerar "som det ska"

---

### Mötesägare / samordnare
**Behov:**
- Leder möten
- Bjuder in deltagare (internt/externt)
- Vill ha kontroll på mötesrum, inspelning och ordning

**Vårt löfte:**
- Fullständig kontroll via Snacka-kanal
- Tydliga verktyg för moderering
- Automatisk loggning av allt

---

### Support / IT
**Behov:**
- Felsöker möten
- Behöver spårbarhet
- Vill se koppling mellan användare, möten och kanaler

**Vårt löfte:**
- Ett mötes-ID räcker för felsökning
- Tydlig kedja mellan system
- Komplett loggning

---

## UX-resa: Före, under och efter möte

### 📅 Före mötet – planering och initiering

#### Scenario A: Spontant möte från chatt

**Användarsteg:**
1. Användaren befinner sig i en kanal eller direktchatt i Snacka
2. Klickar på **"Starta möte"** eller skriver `/meet`
3. Mötet startar inom sekunder

**Vad systemet gör:**
- Skapar ett Snacka Meet-rum
- Kopplar mötet till aktuell kanal
- Visar möteslänk direkt i chatten
- Tillämpar standardpolicy automatiskt

**Användarupplevelse:**
✅ Ingen fråga om inställningar (standardpolicy gäller)
✅ Mötet är redo inom sekunder
✅ Alla i kanalen ser länken
✅ Klicka och gå med – klart!

**Tidsåtgång:** <5 sekunder från `/meet` till möte börjar

---

#### Scenario B: Schemalagt möte via Outlook

**Användarsteg:**
1. Användaren skapar ett möte i Outlook
2. Väljer **"Snacka Meet-möte"** (tillägg eller standardknapp)
3. Skickar inbjudan

**Vad systemet gör:**
- Skapar ett mötesrum i Snacka Meet
- Lägger in möteslänk i kalenderinbjudan
- Skapar (eller kopplar) en Snacka-kanal
- Skickar notifiering till alla inbjudna i Snacka
- Påminner 5 minuter innan mötet

**Användarupplevelse:**
✅ Samma flöde som vid Teams/Skype
✅ Snacka blir automatiskt mötesytan
✅ Kanal skapas automatiskt för diskussion
✅ Påminnelse kommer i Snacka

**Tidsåtgång:** <10 sekunder från "Snacka Meet" till inbjudan skickad

---

### 🎥 Under mötet – närvaro och kontext

#### När mötet startar

**Automatiska händelser:**
- Användarens status i Snacka ändras till **"I möte"**
- Kanalen visar:
  - Pågående möte (grön indikator)
  - Aktiva deltagare (live-lista)
  - Möteslänk för sent anslutna

**Användarupplevelse:**
✅ Kollegor ser att du är i möte
✅ Färre störande meddelanden
✅ Sent anslutna hittar enkelt in

---

#### Under mötet

**Chatt och video tillsammans:**
Kanalen används för:
- Länkar som delas under mötet
- Snabba frågor utan att avbryta talare
- Beslut och anteckningar
- Filer som refereras

**Mötesledarverktyg:**
Mötesägare kan via Snacka:
- Låsa mötet (inga fler kan gå med)
- Se deltagarlista i realtid
- Avsluta mötet för alla
- Starta/stoppa inspelning

**Användarupplevelse:**
✅ Chatt och video känns som samma arbetsyta
✅ Ingen växling mellan verktyg i onödan
✅ Allt sparas i kanal-historiken
✅ Mötesägare har kontroll

---

### 📝 Efter mötet – uppföljning och kontinuitet

#### När mötet avslutas

**Systemet postar automatiskt i kanalen:**
```
📊 Möte avslutat - Sprint Planning

🕐 Tid: 45 minuter (14:00-14:45)

👥 Deltagare (8):
- Johan Hagman
- Andreas Hebert
- Jimmy Hammarberg
- Pelle Ignatius
- [...]

📹 Inspelning: [Länk] (om tillåtet)
📄 Anteckningar: Se chatt-historik ovan
```

**Användarupplevelse:**
✅ Historik finns kvar
✅ Nya teammedlemmar kan läsa ikapp
✅ Möten blir spårbara
✅ Inspelningar lätt att hitta
✅ Beslut dokumenterade i chatt

---

## Närvaro & status – användarens "tillgänglighet"

### Källor till status
1. **Aktivt möte** (högst prioritet) → "I möte" 🔴
2. **Exchange kalender** → "Upptagen" 🟡
3. **Manuell status** → "Tillgänglig" / "Stör ej" 🟢

### Prioritetsordning
```
Aktivt Snacka Meet-möte → Visar "I möte"
     ↓ (om inget möte)
Exchange kalender upptagen → Visar "Upptagen"
     ↓ (om inget kalenderblock)
Manuell status → Visar vad användare satt
```

### UX-effekt
✅ **Minskade avbrott** - Kollegor vet när du är ledig
✅ **Tydligare samarbetsmönster** - Ser vem som är i samma möte
✅ **Färre missförstånd** - Status uppdateras automatiskt

---

## Notifieringar och länkbeteende

### Principer
- **Klick ska alltid leda rätt** - En länk, rätt destination
- **Samma länk fungerar på webb och klient** - Inget val behövs
- **Användaren ska inte behöva välja applikation** - Deep links hanterar detta

### Exempel på länkbeteende

| Var användaren klickar | Vad som händer |
|------------------------|----------------|
| Möteslänk i Outlook | → Öppnar Snacka Meet direkt |
| Kanal-länk i kalender | → Öppnar Snacka-kanalen |
| Påminnelse i Snacka | → "Starta möte" knapp (direct join) |
| Möteslänk i email | → Öppnar Snacka Meet (webb om ej inloggad) |

**Användarupplevelse:**
✅ Inga frågor om "Öppna i app eller webb?"
✅ Inga felaktiga länkar
✅ Fungerar från mobil, desktop och webb

---

## Smarta funktioner (framtid)

Exempel på funktioner som stärker helheten:

### Automatisk påminnelse
```
🔔 Möte börjar om 5 minuter
Sprint Planning
[Starta möte] [Visa kanal]
```

### Snabbkommandon
```
/meet              → Starta möte nu
/meet tomorrow 14  → Boka möte imorgon kl 14
/meet standup      → Använd standup-mall
```

### Mötesmallar
- **Standup** (15 min, kamera av, inspelning av)
- **Workshop** (2h, whiteboard aktiverat, inspelning på)
- **Kris** (omedelbart möte, alla managers notifierade)

### Kanal per möte
- Automatisk kanal skapas för varje schemalagt möte
- Arkiveras automatiskt efter mötet
- Eller: återanvänd befintlig kanal (admin-inställning)

**Not:** Dessa funktioner planeras för v2+

---

## Design-principer för utveckling

### Snabbt är viktigt
- Möten ska starta inom 5 sekunder
- API-calls <2s response time
- Inga onödiga klick eller val

### Förväntningar matchar verklighet
- Samma beteende varje gång
- Tydliga felmeddelanden
- Transparent status (vad händer nu?)

### Kontexten är kung
- Visa rätt information vid rätt tillfälle
- Kanalen är mötets hem
- Historik alltid tillgänglig

### Aldrig överraska användaren
- Notifieringar ska vara relevanta
- Statusändringar ska vara förväntade
- Ingen "magisk" funktionalitet utan förklaring

---

## Success metrics för UX

### Snabbhet
- ✅ 95% av möten startar inom 5 sekunder
- ✅ API response time <2s (P95)

### Användbarhet
- ✅ 80%+ av användare kan starta möte utan träning
- ✅ <5 support-ärenden/vecka relaterat till mötesstartande

### Adoption
- ✅ 80% av användare använder Snacka Meet inom 1 månad
- ✅ Minskning i Teams/Skype-användning med 60%

### Nöjdhet
- ✅ NPS >40 efter 3 månader
- ✅ 80%+ säger "det är enkelt att använda"

---

*Senast uppdaterad: 2025-02-11*
