---
title: Databaser
description: "Skapa, byta namn på och ta bort databaser i SQL Server, SQLite och MySQL."
author: Marcus Ackre Medina
parent: SQL
nav_order: 70
---
# Databaser

## Introduktion

Välkommen till Detta avsnitt som handlar om databaser! Här kommer vi att utforska olika aspekter av databaser inom programmering. Vi kommer att lära oss hur man skapar en databas, hur man säkert byter namn på den, samt hur man tar bort en databas. Men innan vi dyker in i detaljerna, låt oss titta på varför databaser är så viktiga inom programmering och hur de underlättar hanteringen av data.

## TL;DR

Databaser är centrala för programmering och datahantering. Vi lär oss att skapa, döpa om och ta bort databaser. Dessa färdigheter är viktiga för att hantera data på ett säkert och effektivt sätt.

## Vad är en databas?

Innan vi börjar utforska hur man interagerar med databaser är det viktigt att förstå vad en databas faktiskt är. En databas är en strukturerad samling av data som kan lagras, hanteras och åtkommas på ett organiserat sätt. Databaser används för att lagra information för olika applikationer och webbplatser, och de utgör ryggraden i många moderna program.

## Skapa en databas

Nu när vi har en grundläggande förståelse för vad en databas är, låt oss lära oss hur man skapar en databas. I SQL använder vi följande kommando för att skapa en databas:

```sql
CREATE DATABASE databaseName;
```

### Skillnader mellan databassystemen

- SQL Server, MySQL och PostgreSQL: `CREATE DATABASE databaseName;`
- SQLite: har ingen `CREATE DATABASE`. En SQLite-databas är en fil, och den skapas första gången du öppnar den, till exempel med `jdbc:sqlite:databaseName.db` (se [SQLite](sqlite.md)).

Grundsatsen är alltså lika i de tre serverbaserade systemen eftersom den följer SQL-standarden, men SQLite går en egen väg.

## Skapa en databas om den inte finns

Det finns också ett sätt att skapa en databas bara om den inte redan finns. Detta är användbart för att undvika oväntade konflikter. I SQL använder vi följande kommando för att skapa en databas endast om den inte redan finns:

```sql
CREATE DATABASE IF NOT EXISTS databaseName;
```

På detta sätt kan vi säkerställa att databasen skapas bara om den inte redan är tillgänglig.

`IF NOT EXISTS` på `CREATE DATABASE` finns bara i MySQL. I SQL Server skriver du `IF DB_ID(N'databaseName') IS NULL CREATE DATABASE databaseName;`. PostgreSQL har ingen motsvarighet i själva satsen, så där får klienten kolla först. I SQLite behövs det inte, eftersom filen skapas vid behov.

## Ta bort en databas

Att ta bort en databas är en kritisk åtgärd och måste utföras med försiktighet. Innan du tar bort en databas, se till att göra en backup av dess innehåll för att undvika permanent förlust av data. I SQL använder vi följande kommando för att ta bort en databas:

```sql
DROP DATABASE databaseName;
```

Tänk på att detta kommando är oåterkalleligt och all data i databasen kommer att raderas.

### Skillnader mellan databassystemen

- SQL Server, MySQL och PostgreSQL: `DROP DATABASE IF EXISTS databaseName;`
- SQLite: finns inte. Du tar bort databasen genom att radera filen.

`IF EXISTS` gör att satsen inte klagar när databasen redan är borta.

## Ändra namn på databasen

Att ändra namnet på en databas kan vara en riskabel operation, särskilt om databasen används av andra program. Om du ändrar namnet kan det leda till problem med anslutning och dataåtkomst. Innan du ändrar namnet på en databas, se till att inga andra applikationer använder den. För att ändra namnet på en databas i SQL använder vi följande kommando:

```sql
ALTER DATABASE databaseName RENAME TO new_databaseName;
```

Var noga med att vara försiktig när du använder detta kommando för att undvika potentiella problem.

### Skillnader mellan databassystemen

- SQL Server: `ALTER DATABASE databaseName MODIFY NAME = new_databaseName;`
- PostgreSQL: `ALTER DATABASE databaseName RENAME TO new_databaseName;` (du får inte vara ansluten till databasen när du gör det)
- MySQL: stöder inte att byta namn på en databas. Skapa en ny, flytta tabellerna med `RENAME TABLE databaseName.tabell TO new_databaseName.tabell;` och ta sedan bort den gamla med `DROP DATABASE databaseName;`
- SQLite: döp om filen.

Här skiljer sig systemen alltså på riktigt, och det är en bra anledning att läsa dokumentationen för just din databas.

## Termer

Här är en lista över några vanliga termer som används i artikeln:

| Term                | Förklaring                                                  |
| ------------------- | ----------------------------------------------------------- |
| Databas             | En strukturerad samling av data som kan hanteras och lagras |
| SQL                 | Strukturerat frågespråk för databashantering                |
| Backup              | En kopia av data som används för att återställa vid behov    |
| Datahantering       | Processen att organisera och hantera data                   |
| Programmeringsspråk | Ett språk som används för att skapa program och applikationer |
| Kommando            | Ett instruktionsord som används för att utföra en viss uppgift |
| Syntax              | Regler och konventioner för att skriva kod                 |
| Oåterkallelig       | Något som inte kan återställas                              |
| Riskabel            | Något som kan leda till problem eller skada                 |
| Potentiell          | Något som kan hända                                         |
| SQLite    | Ett inbäddat relationsdatabashanteringsverktyg som inte kräver server |
| MySQL     | Ett relationsdatabashanteringsverktyg som kräver en server |
| SQL Server | Ett relationsdatabashanteringsverktyg som kräver en server och mycket minne... och processor... |

## Slutsats

Databaser är en hörnsten inom programmering och datahantering. Genom att kunna skapa, hantera och ta bort databaser kan vi effektivt hantera data för olika applikationer och webbplatser. Vi har även lärt oss vikten av att vara försiktig vid att ändra namnet på en databas för att undvika potentiella problem. Om du vill bli en framgångsrik programmerare är det viktigt att förstå databaser och deras roll inom mjukvaruutveckling.

Tänk på att "ta bort databas" menar precis det. Läs namnet två gånger innan du trycker Enter.

## Obligatorisk dad joke:

Varför var databasens förhållande med användaren så dåligt?

För att det var för många villkor! 😄
