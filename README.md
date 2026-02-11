# Snacka Integration Project - Dokumentation

> Integrering av Rocket.Chat (Snacka), Jitsi Meet (Snacka Meet) och Microsoft Exchange för sömlös mötes- och samarbetsupplevelse.

## Projektöversikt

Snacka är den naturliga samarbetsytan där chatt, möten och kalender hänger ihop utan friktion. Detta projekt integrerar tre huvudsystem:
- **Rocket.Chat (Snacka)** - Chatt och kommunikation
- **Jitsi Meet (Snacka Meet)** - Video- och ljudmöten
- **Microsoft Exchange/Outlook** - Kalender och e-post
- **AD FS** - Autentisering och identitet

## Projektstatus

**Fas:** Projektering  
**Status:** 🟡 Planering pågår  
**Startat:** 2025-02-10

## Team

- **Projektägare:** Johan Hagman
- **Kärnteam:** 
  - Johan Hagman
  - Andreas Hebert
  - Jimmy Hammarberg
  - Pelle Ignatius

## Snabblänkar

- [Målbild och UX-resa](../Start.md)
- [Teamöversikt](docs/01-project/team.md)
- [Arkitekturöversikt](docs/02-architecture/overview.md)
- [MVP-scope](docs/06-mvp/scope.md)
- [PoC-plan](docs/05-poc/README.md)

## Dokumentationsstruktur

```
docs/
├── 01-project/         Projektinformation (team, tidplan, budget)
├── 02-architecture/    Teknisk arkitektur och design
├── 03-integration/     Integrationsdetaljer per system
├── 04-development/     Utvecklingsguider
├── 05-poc/            Proof of Concepts
├── 06-mvp/            MVP-definition
├── 07-operations/     Drift och support
├── 08-risks/          Risk-hantering
└── 09-communication/  Kommunikationsplan
```

## Nästa steg

- [ ] Genomföra PoC 1: AD FS → Rocket.Chat SAML
- [ ] Dokumentera systemintegrationskarta
- [ ] Frysa MVP-scope
- [ ] Lösa externa beroenden (service accounts, åtkomst)

## Kontakt

- **Slack:** #snacka-integration
- **Email:** johan.hagman@yourdomain.se

---

*Senast uppdaterad: 2025-02-10*
