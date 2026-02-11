# Stakeholder-hantering

> Identifiering och kommunikation med projektets intressenter

**Senast uppdaterad:** 2025-02-10

---

## Stakeholder map

```
         Påverkan (på projektet)
           ↑
    Hög   │ 
          │   CEO/VD           │  IT Director
          │   (Keep informed)  │  (Manage closely)
          │                    │  Johan Hagman (PO)
          ├────────────────────┼───────────────────
          │                    │
    Låg   │ Slutanvändare      │  Kärnteam
          │ (Monitor)          │  (Keep satisfied)
          │                    │
          └────────────────────┴───────────────────→
               Låg                         Hög
                        Intresse (i projektet)
```

---

## Stakeholder-kategorier

### 1. Beslutfattare (Manage closely)

#### IT Director
**Namn:** [TBD]  
**Roll:** IT-chef, godkänner budget och resurser  
**Intresse:** Hög (ansvarar för IT-leverans)  
**Påverkan:** Hög (kan stoppa projektet)  
**Behov:**
- Veckovisa statusrapporter
- Eskalering vid risker/blockers
- Budget-tracking

**Kommunikation:**
- **Kanal:** Möte (Teams) + Email
- **Frekvens:** Veckovis
- **Format:** Status dashboard + highlights
- **Ansvarig:** Johan Hagman

---

#### Johan Hagman (Projektägare)
**Roll:** Projektägare, driver projektet  
**Intresse:** Hög (äger leveransen)  
**Påverkan:** Hög (fattar beslut)  
**Behov:**
- Daglig insyn i progress
- Snabb eskalering av problem
- Beslutsstöd

**Kommunikation:**
- **Kanal:** Slack + Daily standups
- **Frekvens:** Dagligen (under aktiv utveckling)
- **Format:** Sprint burndown + blockers
- **Ansvarig:** Teknisk lead / Scrum master

---

### 2. Influencers (Keep satisfied)

#### Kärnteam (Andreas, Jimmy, Pelle)
**Roll:** Utvecklare, teknisk implementation  
**Intresse:** Hög (arbetar på projektet)  
**Påverkan:** Medel (bygger lösningen)  
**Behov:**
- Tydliga user stories och acceptanskriterier
- Teknisk support
- Verktyg och miljöer

**Kommunikation:**
- **Kanal:** Slack #snacka-integration + Daily standups
- **Frekvens:** Dagligen
- **Format:** Sprint planning, retrospectives
- **Ansvarig:** Scrum master

---

#### IT Operations
**Namn:** [TBD]  
**Roll:** Ansvarar för drift av systemen  
**Intresse:** Medel (kommer att drifta lösningen)  
**Påverkan:** Hög (kan blockera deploy till prod)  
**Behov:**
- Runbooks och dokumentation
- Utbildning i nya system
- Involvement i deployment-strategi

**Kommunikation:**
- **Kanal:** Email + Möten
- **Frekvens:** Varje sprint review + ad-hoc
- **Format:** Demo + runbook reviews
- **Ansvarig:** DevOps lead

---

#### Security/Compliance Team
**Namn:** [TBD]  
**Roll:** Säkerställer säkerhet och compliance  
**Intresse:** Medel (ansvarar för säkerhet)  
**Påverkan:** Hög (kan blockera prod-release)  
**Behov:**
- Security review före produktion
- GDPR compliance-analys
- Secrets management-strategi

**Kommunikation:**
- **Kanal:** Möte + Email
- **Frekvens:** Sprint 7 (före release) + ad-hoc
- **Format:** Security audit rapport
- **Ansvarig:** Teknisk lead

---

### 3. Intressenter (Keep informed)

#### CEO/VD
**Namn:** [TBD]  
**Roll:** Övergripande ansvar  
**Intresse:** Låg-medel (strategisk nivå)  
**Påverkan:** Hög (kan stoppa projekt)  
**Behov:**
- High-level status
- Kännedom om stora risker/framgångar

**Kommunikation:**
- **Kanal:** Email
- **Frekvens:** Månadsvis eller vid milstolpar
- **Format:** Executive summary (1 sida)
- **Ansvarig:** Johan Hagman

---

#### Systemägare (Rocket.Chat, Jitsi, Exchange)
**Namn:** [TBD för varje system]  
**Roll:** Ansvarar för respektive extern system  
**Intresse:** Medel (påverkas av integrationen)  
**Påverkan:** Medel (kan facilitera eller blockera)  
**Behov:**
- Information om integration
- Förvarning om ändringar
- Koordinering vid problem

**Kommunikation:**
- **Kanal:** Email + Möten vid behov
- **Frekvens:** Vid PoCs + före deployment
- **Format:** Teknisk dokumentation + varningar
- **Ansvarig:** Teknisk lead

---

### 4. Användare (Monitor)

#### Beta-testare (50 användare)
**Roll:** Testar MVP före full release  
**Intresse:** Hög (early adopters)  
**Påverkan:** Låg (kan ge feedback)  
**Behov:**
- Tydlig kommunikation om vad som testas
- Enkel feedbackkanal
- Snabb support vid problem

**Kommunikation:**
- **Kanal:** Email + Slack #beta-snacka
- **Frekvens:** Sprint 6 (beta start) + dagligen under beta
- **Format:** Beta guide + FAQ
- **Ansvarig:** Johan Hagman

---

#### Slutanvändare (alla medarbetare)
**Roll:** Kommer att använda lösningen  
**Intresse:** Varierar  
**Påverkan:** Låg (men viktigt för adoption)  
**Behov:**
- Information om nya funktioner
- Utbildning/guider
- Support

**Kommunikation:**
- **Kanal:** Email + Intranät + Snacka-kanal
- **Frekvens:** 2 veckor före release + vid release
- **Format:** "What's new" + demo-video + FAQ
- **Ansvarig:** Johan Hagman + Communications

---

## Kommunikationsmatris

| Stakeholder | Vad | När | Kanal | Format | Ansvarig |
|-------------|-----|-----|-------|--------|----------|
| **IT Director** | Status, risker, budget | Veckovis | Möte + Email | Dashboard | Johan |
| **Johan (PO)** | Progress, blockers | Dagligen | Slack | Burndown | Tech Lead |
| **Kärnteam** | User stories, tech | Dagligen | Slack + Standup | Backlog | Scrum Master |
| **IT Ops** | Runbooks, deployment | Sprint review | Möte | Demo + docs | DevOps Lead |
| **Security** | Security review | Sprint 7 | Möte | Audit rapport | Tech Lead |
| **CEO** | High-level status | Månadsvis | Email | 1-pager | Johan |
| **Systemägare** | Integration details | PoC + Deploy | Email + Möte | Tech docs | Tech Lead |
| **Beta-testare** | Test instructions | Sprint 6 | Email + Slack | Guide + FAQ | Johan |
| **Slutanvändare** | New features | 2v före release | Email + Intranät | Demo + guide | Johan + Comms |

---

## Kommunikationsplan per fas

### Vecka -3 (PoCs)
- **IT Director:** "Vi startar PoCs för att validera teknisk genomförbarhet"
- **Systemägare:** "Vi behöver testa integration mot era system"

### Vecka -1 (Kickoff)
- **Kärnteam:** Kickoff-möte, genomgång av projekt
- **IT Director:** "Projektet startar nu, här är planen"
- **CEO:** "FYI: Snacka integration-projekt startar"

### Sprint 1-4 (Foundation + Spontana möten)
- **IT Director:** Veckovisa status-möten
- **Kärnteam:** Daily standups, sprint planning/review
- **IT Ops:** Delta i sprint reviews

### Sprint 5-6 (Schemalagda möten + Beta)
- **Beta-testare:** "Ni är utvalda som beta-testare, här är guiden"
- **IT Ops:** "Beta börjar snart, var beredd på support-frågor"
- **IT Director:** "Beta-fas startar vecka X"

### Sprint 7-8 (Polish + Production)
- **Slutanvändare:** 
  - **2 veckor före:** "Nytt sätt att boka möten kommer"
  - **1 vecka före:** Demo + FAQ
  - **Vid release:** "Snacka Meet är nu live!"
- **IT Director:** "Production release planerad vecka X"
- **CEO:** "Projekt lyckat, här är resultatet"

---

## Eskaleringsprocess

### Nivå 1: Team-nivå
**När:** Dagliga blockers eller tekniska problem  
**Hanteras av:** Scrum master / Tech lead  
**Tid:** Lösas inom 24h

### Nivå 2: Projektägare
**När:** Blockers som påverkar timeline (>2 dagar)  
**Eskaleras till:** Johan Hagman  
**Tid:** Lösas inom 48h

### Nivå 3: IT Director
**När:** Kritiska risker, resursbrist, blockers >1 vecka  
**Eskaleras till:** IT Director  
**Tid:** Lösas inom 1 vecka

### Nivå 4: CEO
**När:** Projekt kan inte leverera, budget överskrids kraftigt  
**Eskaleras till:** CEO  
**Tid:** Akut eskalering

---

## Resistance management

### Potentiella motståndare

**IT Ops:** "Vi har redan för mycket att göra"
- **Strategi:** Involvera tidigt, visa värdet, erbjuda utbildning

**Slutanvändare:** "Jag är van vid det gamla sättet"
- **Strategi:** Gör det enkelt, visa fördelarna, support vid övergång

**Systemägare:** "Integrationen kan påverka vårt system negativt"
- **Strategi:** Transparent kommunikation, PoCs visar säkerhet, minimal påverkan

---

## Success metrics

- **Stakeholder satisfaction:** Survey efter projekt
- **Communication effectiveness:** Respons på emails/möten
- **Escalation rate:** Antal eskaleringar (målsättning: <5 under projektet)
- **User adoption:** 80% av användare använder nya lösningen inom 1 månad

---

*Senast uppdaterad: 2025-02-10*
