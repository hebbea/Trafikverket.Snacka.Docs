# Team och roller

## Kärnteam

| Namn | Roll | Ansvar | Kontakt |
|------|------|--------|---------|
| Johan Hagman | Projektägare | Övergripande ansvar, beslut, stakeholder-hantering | johan.a.hagman@trafikverket.se |
| Andreas Hebert | Teammedlem | Systemspecialist/Systemutvecklare | andreas.hebert@trafikverket.se |
| Jimmy Hammarberg | Teammedlem | Systemvetare/Testare | jimmy.hammarberg@trafikverket.se |
| Pelle Ignatius | Teammedlem | Systemarkitekt | pelle.ignatius@trafikverket.se |

## Roller som behöver fyllas

- [ Pelle Ignatius ] **Teknisk lead/Arkitekt** - Tekniska beslut, arkitekturöversikt
- [ Johan Hagman ] **Scrum Master** - Facilitera sprints, remove blockers
- [ Andreas Hebert ] **DevOps Lead** - CI/CD, infrastruktur, deployment
- [ Jimmy Hammarberg ] **QA Lead** - Test-strategi, kvalitetssäkring
- [ Andreas Hebert, Claud ] **.NET utvecklare (3-5st)** - Kodning, unit tests
- [ Andreas Hebert, Claud ] **Integrationsutvecklare** - Externa system-integrationer

## RACI-matris

| Aktivitet | Projektägare | Teknisk Lead | Utvecklare | Ops |
|-----------|--------------|--------------|------------|-----|
| Arkitekturbeslut | A | R | C | I |
| MVP-definition | R/A | C | C | I |
| API-design | I | A | R | C |
| Utveckling | I | A | R | I |
| Code review | I | A | R | I |
| Deployment | I | C | C | R |
| Drift | I | C | I | R |
| PoC-genomförande | A | R | R | C |
| Användarguider | R | I | I | I |

**R** = Responsible (gör arbetet)  
**A** = Accountable (slutansvarig)  
**C** = Consulted (konsulteras)  
**I** = Informed (informeras)

## Kommunikation

- **Daily standups:** 09:00, 15 min (under aktiv utveckling)
- **Sprint planning:** Måndag morgon, varannan vecka
- **Sprint review:** Fredag eftermiddag, varannan vecka
- **Tekniska diskussioner:** Slack #snacka-integration
- **Projektstatusrapporter:** Veckovis till stakeholders

## Arbetssätt

- **Agilt:** Scrum med 2-veckors sprints
- **Version control:** Git, feature branches
- **Code review:** Alla PRs kräver minst 1 godkännande
- **Definition of Done:** 
  - Kod skriven och testad
  - Unit tests (>80% coverage)
  - Integration test (om relevant)
  - Code review godkänd
  - Dokumentation uppdaterad
  - Merged till main

## Extern support

| System | Kontaktperson | När behövs |
|--------|---------------|------------|
| Rocket.Chat | TBD | API-access, konfiguration |
| Jitsi Meet | TBD | Webhook setup, kapacitet |
| Exchange | TBD | Service account, API-access |
| AD FS | TBD | SAML configuration |
| Nätverk | TBD | Firewall-regler, DMZ |

---

*Senast uppdaterad: 2025-02-10*
