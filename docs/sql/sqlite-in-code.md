---
title: "SQLite i Java"
description: "Från tom Maven-applikation till en SQLite-databas i Java: JDBC-drivrutinen, pom.xml, executeUpdate, executeQuery och parametrar."
parent: "SQL"
nav_order: 150
---

# SQLite i Java

**Verktyg:** JDK 21, Maven, JDBC-drivrutinen `org.xerial:sqlite-jdbc`

Hittills har vi pratat med databasen via [DB Browser](sqlite-browser.md). Nu låter vi ett Java-program göra jobbet: skapa en databas, fylla den med data och ställa frågor.

## 1. Skapa projektet

Vi döper alla databasprojekt till `SQLite_...`. Det här heter `SQLite_Live`. Det är ett vanligt Maven-projekt med en `Main`-klass.

**I terminalen:**

```bash
mvn archetype:generate -DgroupId=se.exempel -DartifactId=SQLite_Live -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
cd SQLite_Live
```

**I IntelliJ:**
*New Project* → välj **Maven** → döp projektet till `SQLite_Live` → välj JDK 21 → *Create*.

Hur du installerar JDK och Maven står under [JDK och Maven](../tools/installation/jdk-and-maven.md).

## 2. Lägg till beroendet

Java kan inte prata med SQLite direkt. Vi behöver en **JDBC-drivrutin**, alltså ett färdigt kodbibliotek som någon annan har skrivit och publicerat på Maven Central. Den vi behöver heter `sqlite-jdbc` och kommer från Xerial.

Öppna `pom.xml` och lägg till i `<dependencies>`:

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.55.0.0</version>
</dependency>
```

Nästa gång du bygger hämtar Maven paketet från Maven Central. I IntelliJ kan du även högerklicka på `pom.xml` → *Maven* → *Reload project*. Du kan få ett högre versionsnummer än 3.55.0.0 om det har kommit en nyare version, och det gör inget.

`sqlite-jdbc` innehåller själva SQLite-motorn för Windows, Mac och Linux, så du behöver inte installera SQLite separat.

Behöver du ett annat Java-språknivå i projektet? Sätt `<maven.compiler.release>21</maven.compiler.release>` under `<properties>`.

## 3. Huvudprogrammet

Nu till `Hello.java`. Programmet delas upp i två delar:

```java
public static void main(String[] args) throws SQLException, IOException {
    Scanner scanner = new Scanner(System.in);

    createAndSeed(scanner);   // Skapar databas och fyller den med data
    query(scanner);           // Ställer frågor

    // Städa upp
    Files.deleteIfExists(Path.of("hello.db"));
}
```

`main` gör tre saker: skapar och fyller databasen, ställer en fråga och städar upp efter sig. Kommentera bort städningen om du vill öppna `hello.db` i DB Browser efteråt. Filen ligger i projektmappen.

## 4. Öppna en koppling

```java
try (Connection connection = DriverManager.getConnection("jdbc:sqlite:hello.db");
     Statement statement = connection.createStatement()) {
```

En **connection** (koppling) är vår linje till databasen. Strängen `"jdbc:sqlite:hello.db"` kallas *connection string* (eller JDBC-URL) och anger vilken fil vi vill använda. Finns filen inte så skapar SQLite den.

`try (...)` är *try-with-resources*: kopplingen stängs automatiskt när blocket är klart. Det slipper vi alltså komma ihåg själva.

## 5. Skapa tabellen och lägg in data

```java
statement.executeUpdate("""
        CREATE TABLE user (
            id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL
        )
        """);

int svar = statement.executeUpdate("""
        INSERT INTO user
        VALUES (1, 'Brice'),
               (2, 'Alexander'),
               (3, 'Nate')
        """);
System.out.println(svar); // 3 = 3 nya rader i tabellen
```

Ett **Statement** är en SQL-sats som vi vill köra. Vi får det från kopplingen.

SQL-koden är samma som du har skrivit i DB Browser. De tre citattecknen `"""` är ett *text block*, och med det kan vi skriva SQL på flera rader utan krångel.

`executeUpdate()` används när vi *gör* något (CREATE, INSERT, UPDATE, DELETE) och inte *frågar* efter något. Metoden svarar med hur många rader som påverkades, i det här fallet 3.

## 6. Lägg till en rad från användaren, med parameter

```java
System.out.print("Name: ");
String name = scanner.nextLine();

try (PreparedStatement insert = connection.prepareStatement(
        "INSERT INTO user (name) VALUES (?)")) {
    insert.setString(1, name);
    insert.executeUpdate();
}
```

Nu ska användaren skriva in ett namn. Lägg märke till att vi **inte** klistrar in namnet direkt i SQL-strängen. Vi skriver `?` som en platshållare och skickar värdet separat med `setString`. Parametrarna numreras från **1**.

Varför? Om vi hade byggt strängen själva, till exempel `"... VALUES ('" + name + "')"`, så kunde användaren skriva in egen SQL-kod. Det kallas **[SQL injection](sql-injection.md)**. Med parametrar behandlas värdet alltid som data och aldrig som kod.

Vi skickar inte med något `id`. Kolumnen har `AUTOINCREMENT`, så databasen väljer nästa lediga nummer.

## 7. Vilket id fick vi?

```java
try (ResultSet rs = statement.executeQuery("SELECT last_insert_rowid()")) {
    rs.next();
    long newId = rs.getLong(1);
    System.out.println("Your new user ID is " + newId + ".");
}
```

`last_insert_rowid()` är en SQLite-funktion som returnerar id:t för raden vi nyss lade in. Svaret är **ett enda värde**, men vi läser det som alla andra svar via en `ResultSet`. `rs.next()` flyttar till första raden, och `getLong(1)` hämtar kolumn 1 (JDBC räknar kolumner från 1).

## 8. Ställ en fråga och läs svaret

```java
static void query(Scanner scanner) throws SQLException {
    System.out.print("User ID: ");
    int id = Integer.parseInt(scanner.nextLine());

    try (Connection connection = DriverManager.getConnection("jdbc:sqlite:hello.db");
         PreparedStatement statement = connection.prepareStatement(
                 "SELECT name FROM user WHERE id = ?")) {
        statement.setInt(1, id);

        try (ResultSet rs = statement.executeQuery()) {
            while (rs.next()) {
                System.out.println("Hello, " + rs.getString(1) + "!");
            }
        }
    }
}
```

Först frågar vi användaren efter ett id. Sedan öppnar vi en ny koppling till samma fil och skriver en `SELECT` med en parameter, på samma sätt som i steg 6.

`executeQuery()` används när vi förväntar oss **rader** tillbaka. Vi får en *ResultSet* som vi går igenom rad för rad:

- `rs.next()` flyttar fram till nästa rad och svarar `false` när raderna är slut.
- `rs.getString(1)` hämtar kolumn nummer 1 (den första i vår `SELECT`) som en sträng.

## Sammanfattning: tre sätt att köra SQL

| Metod | När | Svarar med |
|---|---|---|
| `executeUpdate()` | CREATE, INSERT, UPDATE, DELETE | antal påverkade rader |
| `executeQuery()` | SELECT som ger rader (även ett enda värde som `COUNT(*)`) | en `ResultSet` att loopa igenom |
| `PreparedStatement` | alla satser med värden från användaren | samma som ovan, med `?` och `setXxx` |

## Hela koden

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Scanner;

public class Hello {
    public static void main(String[] args) throws SQLException, IOException {
        Scanner scanner = new Scanner(System.in);

        createAndSeed(scanner);
        query(scanner);

        // Städa upp
        Files.deleteIfExists(Path.of("hello.db"));
    }

    static void createAndSeed(Scanner scanner) throws SQLException {
        try (Connection connection = DriverManager.getConnection("jdbc:sqlite:hello.db");
             Statement statement = connection.createStatement()) {

            statement.executeUpdate("""
                    CREATE TABLE user (
                        id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
                        name TEXT NOT NULL
                    )
                    """);

            int svar = statement.executeUpdate("""
                    INSERT INTO user
                    VALUES (1, 'Brice'),
                           (2, 'Alexander'),
                           (3, 'Nate')
                    """);
            System.out.println(svar); // 3 = 3 nya rader i tabellen

            System.out.print("Name: ");
            String name = scanner.nextLine();

            try (PreparedStatement insert = connection.prepareStatement(
                    "INSERT INTO user (name) VALUES (?)")) {
                insert.setString(1, name);
                insert.executeUpdate();
            }

            try (ResultSet rs = statement.executeQuery("SELECT last_insert_rowid()")) {
                rs.next();
                long newId = rs.getLong(1);
                System.out.println("Your new user ID is " + newId + ".");
            }
        }
    }

    static void query(Scanner scanner) throws SQLException {
        System.out.print("User ID: ");
        int id = Integer.parseInt(scanner.nextLine());

        try (Connection connection = DriverManager.getConnection("jdbc:sqlite:hello.db");
             PreparedStatement statement = connection.prepareStatement(
                     "SELECT name FROM user WHERE id = ?")) {
            statement.setInt(1, id);

            try (ResultSet rs = statement.executeQuery()) {
                while (rs.next()) {
                    System.out.println("Hello, " + rs.getString(1) + "!");
                }
            }
        }
    }
}
```

## Kör programmet

Programmet kördes med `Ada` och `4` som indata:

```
3
Name: Your new user ID is 4.
User ID: Hello, Ada!
```

(När indata kommer från en pipe syns inte det du skriver. Kör du programmet i terminalen står dina svar efter `Name:` och `User ID:`.)

Allt ligger i en klass än så länge, och det blir rörigt när programmet växer. I [Lastmanifestet](load-manifest.md) samlar vi databaskoden i en egen klass.
