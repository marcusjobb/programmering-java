---
title: Constraints
description: "Begränsningar i SQL: PRIMARY KEY, NOT NULL, UNIQUE, CHECK och FOREIGN KEY."
author: Marcus Ackre Medina
parent: SQL
nav_order: 90
---
# Constraints

Vem stoppar någon från att spara en person som är -5 år gammal? Det gör vi, redan i tabellen.

Begränsningar i SQL för att säkerställa datan i tabeller

### Introduktion

Välkommen till Detta avsnitt om SQL-Constraints, ett kraftfullt verktyg för att begränsa datan
i en tabell. I SQL finns det två typer av constraints som vi ska utforska: Primary Key och
Foreign Key. Dessa constraints hjälper oss att säkerställa att tabellerna innehåller korrekt
och sammanhängande data. Låt oss ta en närmare titt på hur dessa constraints fungerar och
varför de är så viktiga inom SQL.

### TL;DR

SQL-Constraints är ett sätt att begränsa datan i en tabell för att säkerställa att den är
korrekt och sammanhängande. Det finns två typer av constraints: Primary Key, som används för
att identifiera unika rader i en tabell, och Foreign Key, som används för att koppla ihop
tabeller med varandra.

### När du läst detta ska du kunna

- Förstå och förklara vad SQL-Constraints är och deras relevans inom SQL.
- Diskutera användningen av Primary Key och Foreign Key för att säkerställa korrekt data i
  tabeller.
- Skapa tabeller med rätt constraints för att uppnå databasens integritet.
- Använda exempelkod för att koppla ihop tabeller och hämta data med hjälp av constraints.

### Vad är SQL-Constraints?

SQL-Constraints är ett verktyg inom SQL som används för att begränsa datan i en tabell på
olika sätt. Två viktiga typer av constraints är:

### Primary Key

Primary Key är ett unikt värde för varje rad i en tabell och används för att identifiera
varje rad på ett entydigt sätt. Det fungerar som en unik identifierare för varje post i
tabellen och används också för att koppla ihop tabeller genom relationer. I en tabell kan
det bara finnas en Primary Key och den kan inte ha ett NULL-värde.

### Foreign Key

Foreign Key är ett värde i en tabell som refererar till ett Primary Key-värde i en annan
tabell. Det används för att skapa relationer mellan tabeller och säkerställa referentiell
integritet. En tabell kan ha flera Foreign Keys. Till skillnad från Primary Key får en Foreign Key
vara NULL (en order utan kund, till exempel), om kolumnen inte är deklarerad `NOT NULL`.

### Fördelar

Att använda SQL-Constraints har flera fördelar. Genom att använda Primary Key kan vi
säkerställa att varje rad i en tabell har en unik identifierare, vilket förenklar
datahanteringen och sökningar. Foreign Key gör det möjligt för oss att skapa relationer
mellan tabeller och utföra komplexa frågor som involverar data från flera tabeller
samtidigt.

### Begränsningar

Även om SQL-Constraints är kraftfulla har de också några begränsningar. Till exempel kan
det vara utmanande att hantera komplexa datastrukturer som kräver sammansatta Primary Keys
eller Foreign Keys. Dessutom kan felaktiga constraints orsaka problem med dataintegriteten
och leda till svårigheter vid uppdateringar eller borttagning av data.

### Exempelkod - Användning av Constraints

Låt oss titta på ett exempel där vi skapar två tabeller, Person och Orders, och använder
Primary Key och Foreign Key för att koppla ihop dem:

```sql
CREATE TABLE Person (
    PersonId int NOT NULL PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);

CREATE TABLE Orders (
    OrderID int NOT NULL PRIMARY KEY,
    OrderDate date NOT NULL,
    PersonId int NOT NULL,
    FOREIGN KEY (PersonId) REFERENCES Person(PersonId)
);
```

I detta exempel skapar vi en relation mellan Person och Orders genom att använda Foreign Key.
PersonID i Orders refererar till PersonID i Person-tabellen.

För att koppla ihop tabellerna och visa information från båda kan vi använda en `INNER JOIN`:

```sql
SELECT * FROM Person
INNER JOIN Orders ON Person.PersonId = Orders.PersonId;
```

Frågan hämtar de rader där primary key-värdet i `Person` matchar foreign key-värdet i `Orders`.


### Fler constraints: NOT NULL, UNIQUE, CHECK och DEFAULT

Primary key och foreign key är inte de enda reglerna. Fyra till gör att tabellen själv stoppar skräpdata. Vem hindrar någon från att spara en person som är -5 år gammal? Det gör `CHECK`:

```sql
CREATE TABLE Person (
    PersonId INT NOT NULL PRIMARY KEY,
    LastName VARCHAR(255) NOT NULL,
    FirstName VARCHAR(255),
    Email VARCHAR(255) UNIQUE,
    Age INT CHECK (Age >= 0),
    City VARCHAR(255) DEFAULT 'Okänd'
);

INSERT INTO Person (PersonId, LastName, FirstName, Email, Age)
VALUES (1, 'Skywalker', 'Leia', 'leia@example.com', 23);
```

Raden går in, och `City` får värdet `Okänd` av sig själv. Nu bryter vi mot reglerna, en i taget:

```sql
INSERT INTO Person (PersonId, LastName, Age) VALUES (2, 'Solo', -5);
INSERT INTO Person (PersonId, LastName, Email) VALUES (3, 'Solo', 'leia@example.com');
INSERT INTO Person (PersonId, FirstName) VALUES (4, 'Chewbacca');
```

Alla tre avvisas (här med SQLites felmeddelanden, de andra databaserna säger samma sak med egna ord):

```text
CHECK constraint failed: Age >= 0
UNIQUE constraint failed: Person.Email
NOT NULL constraint failed: Person.LastName
```

| Constraint | Vad det kräver |
|------------|----------------|
| `NOT NULL` | Kolumnen måste ha ett värde |
| `UNIQUE` | Inga två rader får ha samma värde i kolumnen (till skillnad från primary key får du ha flera sådana per tabell) |
| `CHECK (villkor)` | Villkoret måste vara sant för raden |
| `DEFAULT värde` | Värdet som används när du inte anger något. Strikt sett ingen begränsning, men hör ihop med dem |

Exemplen är körda i SQLite, MySQL 8 och PostgreSQL 16.

### Referenser

Vill du lära dig mer om SQL-Constraints? Kolla in
[SQL Constraints](https://www.w3schools.com/sql/sql_constraints.asp) för mer information och
exempel.

### Slutsats

Constraints är ett kraftfullt verktyg inom SQL som hjälper oss att säkerställa att datan i
våra tabeller är korrekt och sammanhängande. Genom att använda Primary Key och Foreign Key
kan vi skapa relationer mellan tabeller och effektivt hantera våra data. Så nästa gång du
designar en databas, se till att använda Constraints för att uppnå bästa möjliga
dataintegritet och prestanda! Happy coding! 😊
