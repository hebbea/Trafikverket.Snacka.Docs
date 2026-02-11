# Snabbstart - Snacka Integration Docs

## Vad du har fått

En komplett dokumentationsstruktur för Snacka Integration Project. Alla dokument är förifyllda med relevant information från våra diskussioner.

## Struktur

```
snacka-docs/
├── README.md                    ← Börja här!
├── CHECKLIST.md                 ← Använd för att spåra färdigställande
├── CHANGELOG-OIDC.md            ← Ändringslogg OIDC-uppdatering
│
├── docs/
│   ├── 01-project/              Projektinformation
│   │   ├── team.md              ✅ Team och roller
│   │   ├── timeline.md          ✅ Detaljerad tidplan
│   │   └── stakeholders.md      ✅ Stakeholder-hantering
│   │
│   ├── 02-architecture/         Teknisk arkitektur
│   │   ├── overview.md          ✅ Arkitekturöversikt
│   │   ├── sequence-diagrams.md ✅ Sekvensdiagram (NYT!)
│   │   └── decisions/           Architecture Decision Records
│   │       ├── 001-use-dotnet-microservices.md  ✅
│   │       ├── 002-use-postgresql.md            ✅
│   │       └── 003-use-adfs-oidc.md             ✅
│   │
│   ├── 03-integration/          Systemintegrationer
│   │   └── systems.md           ✅ Komplett systemkarta
│   │
│   ├── 04-development/          Utvecklingsguider
│   │   └── user-experience.md   ✅ UX-resa (NYT!)
│   │
│   ├── 05-poc/                  Proof of Concepts
│   │   └── README.md            ✅ PoC-plan
│   │
│   ├── 06-mvp/                  MVP-definition
│   │   └── scope.md             ✅ MVP scope
│   │
│   ├── 07-operations/           Drift och support
│   │   ├── policies.md          ✅ Policy och regelverk (NYT!)
│   │   └── runbooks/            [fyll i under projektet]
│   │
│   ├── 08-risks/                Risk-hantering
│   │   └── risk-register.md     ✅ Riskregister
│   │
│   └── 09-communication/        Kommunikation
│       └── rollout-plan.md      ✅ Rollout-plan (NYT!)
│
└── templates/                   Mallar att återanvända
    └── poc-template.md          ✅ PoC-mall
```

## Nästa steg

### 1. Initiera Git-repo

```bash
# Gå till mappen
cd snacka-docs

# Initiera Git
git init

# Lägg till filer
git add .

# Första commit
git commit -m "Initial commit: Project documentation structure"

# Lägg till remote (GitHub/Azure DevOps)
git remote add origin <din-repo-url>
git push -u origin main
```

### 2. Fyll i TBD-fält

Gå igenom följande filer och ersätt alla `[TBD]` med faktiska värden:

**Högsta prioritet:**
- [ ] `docs/01-project/team.md` - Fyll i roller som saknas
- [ ] `docs/03-integration/systems.md` - Fyll i versioner, URLs, kontakter för alla system
- [ ] `docs/01-project/stakeholders.md` - Fyll i namn på stakeholders

**Före PoCs:**
- [ ] `docs/05-poc/README.md` - Tilldela ansvariga för varje PoC

### 3. Använd CHECKLIST.md

`CHECKLIST.md` är din vägkarta:
- [ ] Gå igenom alla checkboxar
- [ ] Markera som ✅ när klart
- [ ] Använd för GO/NO-GO beslut före utveckling

### 4. Genomför PoCs

Se `docs/05-poc/README.md` för detaljer. Använd `templates/poc-template.md` för att dokumentera varje PoC.

### 5. Skapa fler ADRs vid behov

När ni fattar viktiga arkitekturbeslut, dokumentera med Architecture Decision Records i `docs/02-architecture/decisions/`.

## Tips

**Versionshantera allt**
- Alla beslut i Git → spårbarhet
- Använd branches för större ändringar
- Pull requests för viktiga dokument

**Håll levande**
- Uppdatera kontinuerligt under projektet
- Varje sprint review → uppdatera status
- Nya risker → lägg till i risk-register

**Dela med teamet**
- Onboarding: Nya teammedlemmar börjar med README.md
- Sprint planning: Referera till user stories i scope.md
- Retrospectives: Uppdatera lessons learned

## Dokumentationsstandard

**Alla dokument har:**
- Titel och syfte högst upp
- "Senast uppdaterad: [datum]" längst ner
- Checkboxar [ ] för tracking
- Status-indikatorer: ✅ ⏳ ❌

**Uppdatera datum**
När du ändrar ett dokument, uppdatera "Senast uppdaterad" längst ner.

## Frågor?

Kontakta Johan Hagman (projektägare)

---

**Lycka till med projektet!** 🚀
