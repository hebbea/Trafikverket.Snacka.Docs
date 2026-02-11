# ADR-002: Use PostgreSQL as Primary Database

**Status:** Accepterad  
**Datum:** 2025-02-10  
**Beslutsfattare:** Johan Hagman, teamet  
**Teknisk lead:** Andreas Hebert

## Kontext och problem

Vi behöver välja en databas för att lagra:
- Mötesinformation (5000/dag = ~1.8M/år)
- Deltagardata
- Event logs
- Presence cache

Databasen måste:
- Klara volymen (5000 möten/dag)
- Stödja transaktioner
- Vara kostnadseffektiv för on-prem
- Ha bra .NET-support

## Beslut

Vi väljer **PostgreSQL 16+** som primär databas.

## Alternativ som övervägdes

### 1. SQL Server
**Fördelar:**
- Native Microsoft-stack
- Excellent .NET integration
- Teamet känner till det
- Bra tooling

**Nackdelar:**
- Licensierad (Standard ~$10,000+)
- Dyrare för on-prem
- Mindre flexibelt för JSON-data

**Varför inte vald:** Hög licenskostnad, sämre JSON-support

### 2. MySQL/MariaDB
**Fördelar:**
- Gratis
- Populär
- Bra community

**Nackdelar:**
- Sämre JSON-support än PostgreSQL
- Mindre avancerade features
- Oracle-ägd (MySQL)

**Varför inte vald:** PostgreSQL är tekniskt överlägsett

### 3. MongoDB
**Fördelar:**
- Excellent JSON/document-support
- Flexibelt schema
- Bra scaling

**Nackdelar:**
- NoSQL - svårare för relationsdata
- Mindre .NET-support än PostgreSQL
- Eventual consistency kan vara problem

**Varför inte vald:** Vi behöver ACID-transactions

## Konsekvenser

### Positiva
- ✅ Gratis (open source)
- ✅ Excellent JSONB-support för flexibel policy-data
- ✅ Bra prestanda för vår volym
- ✅ ACID-transactions
- ✅ Excellent .NET-support via Npgsql
- ✅ Stort community och många extensions
- ✅ Partitioning för large tables
- ✅ Native full-text search
- ✅ Beprövad i produktion

### Negativa
- ⚠️ Teamet måste lära sig PostgreSQL (om de bara känner SQL Server)
- ⚠️ Olika SQL-syntax från SQL Server
- ⚠️ Tooling inte lika integrerat i Microsoft-stack

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| Team inte bekanta med PostgreSQL | Utbildning, dokumentation, pgAdmin för GUI |
| Performance-problem | Connection pooling, indexing, partitioning |
| Backup/restore | Etablera rutiner tidigt, testa regelbundet |

## Tekniska detaljer

### Schema
```sql
-- Använder snake_case för kolumner (PostgreSQL convention)
CREATE TABLE meetings (
    meeting_id UUID PRIMARY KEY,
    title VARCHAR(500) NOT NULL,
    policy_snapshot JSONB,  -- Killer feature!
    ...
);
```

### JSONB exempel
```sql
-- Query på policy-data
SELECT * FROM meetings 
WHERE policy_snapshot->>'AllowRecording' = 'true';

-- GIN index för snabba JSONB queries
CREATE INDEX ON meetings USING gin(policy_snapshot);
```

### Connection pooling
```csharp
// Npgsql har built-in connection pooling
services.AddNpgsqlDataSource(connectionString, builder =>
{
    builder.MaxPoolSize = 100;
    builder.MinPoolSize = 20;
});
```

## Performance estimates

**5000 möten/dag:**
- ~1.8M möten/år
- Med 10 deltagare/möte: ~18M participant records/år
- PostgreSQL kan enkelt hantera detta

**Partitioning-strategi:**
```sql
-- Partition per månad för bättre query performance
CREATE TABLE meetings_2025_02 PARTITION OF meetings
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
```

## Migration från SQL Server (om behövs)

Om vi har gammal data i SQL Server:
1. Export till CSV
2. Import via `COPY` kommando (mycket snabbt)
3. Validera data

## Länkar

- [PostgreSQL dokumentation](https://www.postgresql.org/docs/)
- [Npgsql - .NET Data Provider](https://www.npgsql.org/)
- [EF Core PostgreSQL Provider](https://www.npgsql.org/efcore/)

---

*Senast uppdaterad: 2025-02-10*
