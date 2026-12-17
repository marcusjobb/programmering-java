---
title: Transaktioner och ACID
description: "Vad transaktioner är, varför de behövs och vad ACID-garantierna innebär — med kodexempel i Java och SQLite."
parent: SQL
nav_order: 130
---

# Transaktioner och ACID

## Problemet utan transaktioner

En banköverföring kräver två operationer — dra från konto A, lägg till på konto B. Vad händer om strömmen går ut exakt mellan de två?

Pengarna är dragna från A men aldrig insatta på B. Ingen av kontona stämmer, och ingenting indikerar att något gick fel.

Det är problemet som transaktioner löser.

---

## Vad är en transaktion?

En transaktion grupperar operationer till ett block. Antingen lyckas alla och ändringarna sparas — eller misslyckas någon och allt rullas tillbaka.

```
BEGIN
  dra 100 kr från konto A
  lägg 100 kr på konto B
COMMIT    ← allt lyckades, spara
```

Om något går fel:

```
ROLLBACK  ← ingenting sparas, databasen är oförändrad
```

---

## ACID — fyra garantier

SQLite (och alla seriösa databaser) är ACID-kompatibla.

### A — Atomicity

Allt eller ingenting. Om en operation misslyckas rullas hela transaktionen tillbaka.

### C — Consistency

Databasen förblir i ett giltigt tillstånd. Regler (NOT NULL, UNIQUE, FOREIGN KEY) bryts aldrig — om en regel bryts: automatisk rollback.

### I — Isolation

Transaktioner ser inte varandras halvfärdiga arbete. Medan du håller på ser andra transaktioner gamla värden.

### D — Durability

Committade ändringar överlever allt — strömavbrott, krasch, omstart. SQLite använder en journal-fil som säkerhetskopierar innan den skriver permanent.

---

## Transaktioner i Java med SQLite

I JDBC börjar du en transaktion genom att stänga av `autoCommit`. Därefter gäller ingenting förrän du anropar `commit()`, och `rollback()` ångrar allt sedan förra commit:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Transfer {
    public static void main(String[] args) throws SQLException {
        try (Connection connection = DriverManager.getConnection("jdbc:sqlite:transfer.db")) {
            try (Statement setup = connection.createStatement()) {
                setup.executeUpdate("DROP TABLE IF EXISTS konton");
                setup.executeUpdate("CREATE TABLE konton (id INTEGER PRIMARY KEY, saldo INTEGER NOT NULL CHECK (saldo >= 0))");
                setup.executeUpdate("INSERT INTO konton VALUES (1, 150), (2, 0)");
            }

            transfer(connection, 100);   // går bra
            transfer(connection, 100);   // konto 1 har bara 50 kvar: CHECK stoppar det

            try (Statement s = connection.createStatement();
                 ResultSet rs = s.executeQuery("SELECT id, saldo FROM konton ORDER BY id")) {
                while (rs.next()) {
                    System.out.println("Konto " + rs.getInt(1) + ": " + rs.getInt(2));
                }
            }
        }
    }

    static void transfer(Connection connection, int amount) throws SQLException {
        connection.setAutoCommit(false);   // börja en transaktion
        try (Statement statement = connection.createStatement()) {
            statement.executeUpdate("UPDATE konton SET saldo = saldo - " + amount + " WHERE id = 1");
            statement.executeUpdate("UPDATE konton SET saldo = saldo + " + amount + " WHERE id = 2");

            connection.commit();           // båda lyckades: spara
            System.out.println("Överföring på " + amount + " klar");
        } catch (SQLException e) {
            connection.rollback();         // något gick fel: rulla tillbaka allt
            System.out.println("Överföring på " + amount + " misslyckades, återställd");
        } finally {
            connection.setAutoCommit(true);
        }
    }
}
```

Tabellen har `CHECK (saldo >= 0)`, så den andra överföringen bryter mot en regel mitt i transaktionen. Utskrift:

```
Överföring på 100 klar
Överföring på 100 misslyckades, återställd
Konto 1: 50
Konto 2: 100
```

Den andra överföringen hann dra 100 från konto 1 innan databasen sa nej. Rollbacken ångrade det, så ingen pengar försvann.

---

## Sammanfattning

| Bokstav | Egenskap | Garanti |
|---------|----------|---------|
| A | Atomicity | Allt eller ingenting |
| C | Consistency | Regler bryts aldrig |
| I | Isolation | Transaktioner stör inte varandra |
| D | Durability | Committade data överlever krasch |

---

Vad har vi lärt oss? Allt eller inget. Inga pengar som försvinner halvvägs.

## Träna vidare

| Resurs | Vad |
|--------|-----|
| [W3Schools SQL Transactions](https://www.w3schools.com/sql/sql_ref_transactions.asp) | Transaktionssyntax — BEGIN, COMMIT, ROLLBACK |
| [SQLZoo Using NULL](https://sqlzoo.net/wiki/Using_Null) | Träna på data-integritet och NULL-hantering |
| [SQLite WAL-dokumentation](https://www.sqlite.org/wal.html) | Hur SQLite implementerar durability med Write-Ahead Logging |
