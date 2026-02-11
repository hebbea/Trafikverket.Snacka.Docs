# ADR-001: Use .NET 10 Microservices Architecture

**Status:** Accepterad  
**Datum:** 2025-02-10  
**Beslutsfattare:** Johan Hagman, teamet  
**Teknisk lead:** Andreas Hebert

## Kontext och problem

Vi behöver välja en teknisk arkitektur för integrationslagret som:
- Hanterar 5000 möten/dag
- Integrerar Rocket.Chat, Jitsi Meet och Exchange
- Kan underhållas av vårt .NET-utvecklarteam
- Är skalbar och driftsäker

## Beslut

Vi väljer en **microservices-arkitektur** baserad på **.NET 10** med följande services:
- Meeting Service (API)
- Meeting Processor (Worker)
- Presence Service (API)
- Webhook Handler (API)
- Notification Service (Worker)
- Logging Service (Worker)

## Alternativ som övervägdes

### 1. Node.js Microservices
**Fördelar:**
- Modern, populär stack
- Bra async/await support
- Stort community

**Nackdelar:**
- Vi har .NET-kompetens, inte Node.js
- Skulle kräva rekrytering eller utbildning
- Mindre native integration med Exchange/AD FS

**Varför inte vald:** Kompetens mismatch

### 2. Monolith (.NET)
**Fördelar:**
- Enklare att börja med
- Mindre operational complexity
- Färre moving parts

**Nackdelar:**
- Svårare att skala specifika delar
- Single point of failure
- Deployment av hela applikationen vid varje ändring

**Varför inte vald:** Inte skalbart för 5000 möten/dag

### 3. Low-code (n8n)
**Fördelar:**
- Snabbt att bygga
- Visuellt
- Låg inlärningskurva

**Nackdelar:**
- Begränsad för komplex logik
- Svårt att testa automatiskt
- Scaling limitations

**Varför inte vald:** Inte lämpligt för produktion i denna skala

## Konsekvenser

### Positiva
- ✅ Bygger på teamets befintliga .NET-kompetens
- ✅ Excellent prestanda (kan hantera 5000+ möten/dag)
- ✅ Native integration med Exchange och AD FS
- ✅ Varje service kan skalas oberoende
- ✅ Stark typing minskar runtime-buggar
- ✅ Excellent tooling (Visual Studio, Rider)

### Negativa
- ⚠️ Ökad operational complexity (fler services att drifta)
- ⚠️ Kräver message bus (RabbitMQ)
- ⚠️ Kräver API Gateway
- ⚠️ Mer initial setup-tid
- ⚠️ Distribuerad debugging kan vara svårare

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| För komplex för teamet | Start small - bygg en service i taget |
| Operational overhead | Använd Kubernetes för orkestrering |
| Debugging svårigheter | Implementera distributed tracing (OpenTelemetry) |
| Message queue blir bottleneck | RabbitMQ är beprövat för denna skala |

## Implementationsnoter

1. Börja med Meeting Service och Meeting Processor
2. Lägg till övriga services gradvis
3. Använd shared libraries för gemensam kod (Contracts, Common, Clients)
4. Implementera circuit breakers för externa calls
5. Använd health checks från dag 1

## Länkar

- [Arkitekturöversikt](../overview.md)
- [.NET 10 dokumentation](https://learn.microsoft.com/en-us/dotnet/)
- [Microservices patterns](https://microservices.io/patterns/)

---

*Senast uppdaterad: 2025-02-10*
