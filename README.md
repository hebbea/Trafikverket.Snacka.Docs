# Snacka Integration Project - Dokumentation

> Integrering av Rocket.Chat (Snacka), Jitsi Meet (Snacka Meet) och Microsoft Exchange för sömlös mötes- och samarbetsupplevelse.

## Projektöversikt

**Vision:**
> **Snacka är den naturliga samarbetsytan där chatt, möten och kalender hänger ihop utan friktion.**

Användaren ska:
- Inte behöva veta vilket system som gör vad
- Inte tänka på var möten skapas eller var länkar kommer ifrån
- Uppleva att allt sker i rätt kontext automatiskt

**Ledord för upplevelsen:**
- **Sömlöst** – inga manuella kopplingar
- **Kontextbaserat** – rätt information på rätt plats
- **Förutsägbart** – samma beteende varje gång
- **Tryggt** – tydlig identitet, spårbarhet och policy

### Integrerade system

Snacka är den naturliga samarbetsytan där chatt, möten och kalender hänger ihop utan friktion. Detta projekt integrerar tre huvudsystem:
- **Rocket.Chat (Snacka)** - Chatt och kommunikation
- **Jitsi Meet (Snacka Meet)** - Video- och ljudmöten
- **Microsoft Exchange/Outlook** - Kalender och e-post
- **AD FS** - Autentisering och identitet

## Projektstatus

**Fas:** Projektering klar ✅  
**Status:** 🟢 **REDO ATT STARTA PoCs!**  
**Startat:** 2025-02-10  
**Arkitektur:** 100% beslutad  
**Team:** 100% allokerat  
**Nästa steg:** PoC 1-5 (Vecka -3)

📊 **[→ Se komplett projektstatus](PROJECT-STATUS.md)**

### Senaste uppdateringar (2025-02-11)
- ✅ Alla arkitekturbeslut fattade
- ✅ ADR-006: GitOps med ArgoCD skapad
- ✅ ADR-007: Sealed Secrets skapad
- ✅ Exchange API beslut: EWS
- ✅ Outlook integration beslut: Office Add-in
- ✅ Deployment: Kubernetes + ArgoCD + Helm
- ✅ Monitoring: Prometheus + Grafana + OpenTelemetry

**Inga blockerande beslut kvarstår!** 🎉

## Team

- **Projektägare:** Johan Hagman
- **Kärnteam:** 
  - Johan Hagman
  - Andreas Hebert
  - Jimmy Hammarberg
  - Pelle Ignatius

## Snabblänkar

**Projektunderlag:**
- [Användarupplevelse och UX-resa](docs/04-development/user-experience.md) - Vision, användarroller och scenarion

**Projekt:**
- [Teamöversikt](docs/01-project/team.md)
- [Tidplan](docs/01-project/timeline.md)
- [Stakeholders](docs/01-project/stakeholders.md)

**Arkitektur:**
- [Arkitekturöversikt](docs/02-architecture/overview.md)
- [Sekvensdiagram](docs/02-architecture/sequence-diagrams.md)
- [ADR-001: .NET Microservices](docs/02-architecture/decisions/001-use-dotnet-microservices.md)
- [ADR-002: PostgreSQL](docs/02-architecture/decisions/002-use-postgresql.md)
- [ADR-003: OIDC med AD FS](docs/02-architecture/decisions/003-use-adfs-oidc.md)

**Integration:**
- [Systemkarta](docs/03-integration/systems.md)

**Utveckling:**
- [PoC-plan](docs/05-poc/README.md)
- [MVP-scope](docs/06-mvp/scope.md)

**Drift:**
- [Policy och regelverk](docs/07-operations/policies.md)
- [Riskregister](docs/08-risks/risk-register.md)

**Kommunikation:**
- [Rollout-plan](docs/09-communication/rollout-plan.md)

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
