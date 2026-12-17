---
title: SQLite
description: "SQLite är en filbaserad databas utan server — hela databasen bor i en enda .db-fil. Passar perfekt för lokal utveckling och mindre applikationer."
parent: SQL
nav_order: 40
---

# SQLite

## Vad är SQLite?

SQLite är en relationsdatabas utan server. Hela databasen lagras i en enda fil på disk — `shop.db`, `users.db`, vad du vill. Ingen installation, ingen serverprocess, ingen konfiguration.

```
shop.db  ← det är hela databasen
```

SQLite är troligen den mest använda databasen i världen. Firefox, Android och iOS använder den för lokal datalagring. Det är inte en leksaksdatabas — det är ett genomtänkt verktyg för rätt situationer.

---

## Rätt verktyg för rätt situation

**SQLite passar när:**
- En person eller app skriver åt gången
- Databasen ska följa med applikationen, inte ligga på en server
- Du utvecklar och testar — noll friktion

**SQLite passar inte när:**
- Tusentals användare skriver parallellt
- Databasen ska nås från flera servrar samtidigt

---

## Skapa en databas i Java

> Vill du ha det steg för steg, med projektfil och Maven förklarade? Läs [SQLite i Java](sqlite-in-code.md).

Java pratar med databaser via **JDBC**, ett standard-API som ingår i JDK:n. Varje databas har en egen *drivrutin* som du lägger till som beroende i `pom.xml`. För SQLite heter den `sqlite-jdbc`:

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.55.0.0</version>
</dependency>
```

Hela exemplet, från koppling till utskrift:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class SqliteBasics {
    public static void main(String[] args) throws SQLException {
        // Filen shop.db skapas automatiskt om den inte finns
        try (Connection connection = DriverManager.getConnection("jdbc:sqlite:shop.db");
             Statement statement = connection.createStatement()) {

            statement.executeUpdate("""
                    CREATE TABLE IF NOT EXISTS böcker (
                        id         INTEGER PRIMARY KEY AUTOINCREMENT,
                        titel      TEXT    NOT NULL,
                        författare TEXT    NOT NULL,
                        år         INTEGER
                    )
                    """);

            statement.executeUpdate("""
                    INSERT INTO böcker (titel, författare, år)
                    VALUES ('Pragmatic Programmer', 'Hunt & Thomas', 1999)
                    """);

            try (ResultSet rs = statement.executeQuery("SELECT * FROM böcker")) {
                while (rs.next()) {
                    System.out.println(rs.getInt("id") + ": " + rs.getString("titel"));
                }
            }
        }
    }
}
```

Utskrift:

```
1: Pragmatic Programmer
```

`jdbc:sqlite:shop.db` är *connection string*. Filen `shop.db` skapas automatiskt om den inte finns.

`IF NOT EXISTS` — kör om igen utan att krascha.  
`AUTOINCREMENT` — id räknas upp automatiskt.

`executeQuery()` — för SELECT som returnerar rader.  
`executeUpdate()` — för INSERT, UPDATE, DELETE, CREATE.

Vill du ha en databas helt i Java, utan fil? H2 (`com.h2database:h2`) är en databas skriven i Java som kan köra i minnet. ⚠️ H2 är ej provat i boken.

---

## DB Browser for SQLite

Öppna `.db`-filen visuellt med **DB Browser for SQLite** (sqlitebrowser.org). Perfekt för att se exakt vad din kod gör mot databasen utan att skriva SQL.

---

En hel databas i en enda fil. Coolt va?

## Träna vidare

| Resurs | Vad |
|--------|-----|
| [SQLite officiell dokumentation](https://www.sqlite.org/docs.html) | Fullständig referens för SQLite |
| [W3Schools SQL Tutorial](https://www.w3schools.com/sql/) | SQL-syntax som fungerar i SQLite |
| [SQLZoo SELECT Basics](https://sqlzoo.net/wiki/SELECT_basics) | Interaktiv träning på SELECT — kör direkt i webbläsaren |
