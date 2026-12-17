---
title: "SQL från Java — en rymdmanga"
description: "Piratmetoden och handlarmetoden: executeUpdate, executeQuery och ResultSet berättade av besättningen på fraktskeppet Kometen."
parent: "SQL"
nav_order: 170
---

# SQL från Java till databasen — en rymdmanga

Det finns två sätt att prata med en databas från Java. Antingen *skickar* du något (skapa, ändra, radera) och bryr dig inte om svaret, eller så *frågar* du efter data och vill ha den tillbaka.

Besättningen på fraktskeppet **Kometen** visar hur båda sätten fungerar.

| | | |
|---|---|---|
| ![Sora](images/manga/sora.jpg) | **Kapten Sora** | fattar besluten |
| ![Yuki](images/manga/yuki.jpg) | **Yuki** | kommunikation, öppnar och stänger kanaler |
| ![Kenta](images/manga/kenta.jpg) | **Kenta** | ingenjör, bygger kommandona |
| ![Hoshi](images/manga/hoshi.jpg) | **Doktor Hoshi** | analytiker, tar emot och kontrollerar data |
| ![Raiko](images/manga/raiko.jpg) | **Raiko** | pirat, inte någon vän |
| ![Mamo](images/manga/mamo.jpg) | **Mamo** | handlare med en kappa full av fickor |

> Kapitlen nedan använder SQLite som standardexempel. Vill du byta databas? Se [Välj din databas](#välj-din-databas) längst ner — JDBC-koden är densamma, bara anslutningssträngen och drivrutinen skiljer sig.

## Kapitel 1 — Piratmetoden: kommunikation utan förväntat svar

![Sora](images/manga/sora.jpg)

**Sora:** Ett skepp närmar sig! Yuki, anropa det!

```java
Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db");
```

![Yuki](images/manga/yuki.jpg)

**Yuki:** Öppnar kommunikationskanalen!

```java
// (JDBC öppnar kanalen direkt när kopplingen skapas)
```

![Raiko](images/manga/raiko.jpg)

**Raiko:** Hahaha! Lämna över lasten, annars blir ni rymdskrot!

```java
// (Det här var ingen förhandling)
```

![Sora](images/manga/sora.jpg)

**Sora:** Kenta, förbered för strid!

```java
String sql = "DELETE FROM SpaceShips WHERE Ship = ?";
```

![Kenta](images/manga/kenta.jpg)

**Kenta:** Skölden uppe! Laddar kanonerna!

```java
PreparedStatement ps = conn.prepareStatement(sql);
```

![Sora](images/manga/sora.jpg)

**Sora:** Sikta på piratskeppet!

```java
ps.setString(1, "PirateShip");
```

![Sora](images/manga/sora.jpg)

**Sora:** ELD!

```java
int rows = ps.executeUpdate();
```

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** *justerar glasögonen* Kontrollerar att piratskeppet är borta.

```java
if (rows == 1) {
    System.out.println("Bekräftat. Ett piratskepp mindre.");
}
```

`executeUpdate()` returnerar **antalet rader som påverkades**. Om Hoshi får `0` har vi missat, för då fanns det inget skepp med det namnet.

## Kapitel 2 — Handlarmetoden: kommunikation som returnerar en lista

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** Ett skepp närmar sig. Jag förbereder minnesplats för informationsutbyte.

```java
List<MerchantItem> items = new ArrayList<>(); // record MerchantItem(String item, int price)
```

![Sora](images/manga/sora.jpg)

**Sora:** Yuki, anropa skeppet!

```java
Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db");
```

![Yuki](images/manga/yuki.jpg)

**Yuki:** Öppnar kommunikationskanalen!

```java
// (JDBC öppnar kanalen direkt när kopplingen skapas)
```

![Mamo](images/manga/mamo.jpg)

**Mamo:** Fufufu... jag har precis det ni söker, kapten.

```java
// (Han har det alltid. Frågan är bara vad det kostar.)
```

![Sora](images/manga/sora.jpg)

**Sora:** Visa vad du har.

```java
String sql = "SELECT * FROM MerchantItems WHERE Merchant = ?";
```

![Yuki](images/manga/yuki.jpg)

**Yuki:** Förbereder sökning av varor.

```java
PreparedStatement ps = conn.prepareStatement(sql);
```

![Yuki](images/manga/yuki.jpg)

**Yuki:** Skickar över sökparametrar.

```java
ps.setString(1, "Mamo");
```

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** Förbereder överföring av hans data till oss.

```java
ResultSet rs = ps.executeQuery();
```

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** Tar emot information.

```java
while (rs.next()) {
    items.add(new MerchantItem(rs.getString("Item"), rs.getInt("Price")));
}
```

![Yuki](images/manga/yuki.jpg)

**Yuki:** All data är mottagen. Stänger kanalen.

```java
return items;
```

![Kenta](images/manga/kenta.jpg)

**Kenta:** Eh... varför står det en låda med "GRATISPROV" i lastrummet?

![Mamo](images/manga/mamo.jpg)

**Mamo:** *redan långt borta* Fufufu...

`executeQuery()` öppnar strömmen av rader, och `while (rs.next())` plockar över dem till en lista som du sedan kan loopa igenom:

```java
for (MerchantItem item : items) {
    System.out.println(item.item() + " " + item.price());
}
```

## Kapitel 3 — Parametern som hade fel nummer

![Kenta](images/manga/kenta.jpg)

**Kenta:** Kapten! Programmet kraschade!

```java
String sql = "SELECT * FROM MerchantItems WHERE Merchant = ?";
// ...
ps.setString(2, "Mamo");
```

```
java.lang.ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1
```

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** Logiskt. SQL-satsen har bara en `?`, men vi försökte fylla plats nummer 2. I JDBC räknas parametrarna från **1**, och numret måste matcha platsen i SQL-satsen.

Felmeddelandet beror på drivrutinen. SQLite-drivrutinen i det här exemplet ger `ArrayIndexOutOfBoundsException`, och andra drivrutiner kan bete sig annorlunda. Läs det, så vet du var du ska leta.

> I [SQLite i Java](sqlite-in-code.md) skriver vi parametrarna med `?`. JDBC har inga namngivna parametrar i `PreparedStatement`, så det är ordningen som gäller. Många bibliotek ovanpå JDBC lägger till namn (`:name`), men det är inte JDBC självt.

## Sammanfattning

**Piratmetoden** använder du när du ska *manipulera* data (skapa, ändra eller radera) och inte behöver ta emot några rader:

- Du kör `executeUpdate()`, och den returnerar antalet påverkade rader.
- Vill du ha id:t på en rad du nyss har lagt in (`INSERT`) ber du om det med `Statement.RETURN_GENERATED_KEYS` eller frågar `SELECT last_insert_rowid()`. Det visas i [SQLite i Java, avsnitt 7](sqlite-in-code.md#7-vilket-id-fick-vi) och i [Lastmanifestet](load-manifest.md).

**Handlarmetoden** använder du när du *söker* data och vill ha den tillbaka:

- Du kör `executeQuery()` och läser `ResultSet` rad för rad med `rs.next()`.
- Lägg raderna i en lista (här en `List<MerchantItem>` med en `record`). Varje objekt är **en rad** i resultatet.
- Om listan är tom hittade databasen inget som matchade din sökning.

**Använd alltid parametrar**, oavsett om värdet är text eller en siffra. Det skyddar mot [SQL injection](sql-injection.md), och du slipper tänka på citattecken och decimaltecken.

## Välj din databas

SQL-koden är **identisk** oavsett databas. Det som ändras är tre saker:

| | SQLite | MySQL | PostgreSQL | SQL Server |
|---|---|---|---|---|
| **Maven-beroende** | `org.xerial:sqlite-jdbc` | `com.mysql:mysql-connector-j` | `org.postgresql:postgresql` | `com.microsoft.sqlserver:mssql-jdbc` |
| **JDBC-URL** | `jdbc:sqlite:Space.db` | `jdbc:mysql://localhost:3306/space` | `jdbc:postgresql://localhost:5432/space` | `jdbc:sqlserver://localhost:1433;databaseName=space` |
| **Klasser du skriver** | samma: `Connection`, `PreparedStatement`, `ResultSet` | samma | samma | samma |
| **Server krävs** | Nej | Ja | Ja | Ja |

Det är hela poängen med JDBC: koden använder gränssnitt (`Connection`, `PreparedStatement`) och drivrutinen i `pom.xml` avgör vilken databas som körs.

---

### SQLite — filbaserad, kräver ingen server

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.55.0.0</version>
</dependency>
```

```java
String url = "jdbc:sqlite:Space.db";
```

---

### MySQL — server eller Docker

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>26.10.0</version>
</dependency>
```

Starta en MySQL-server med Docker:

```bash
docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=hemligt --name mysql-space mysql
```

```java
String url = "jdbc:mysql://localhost:3306/space?user=root&password=hemligt";
```

---

### PostgreSQL — server eller Docker

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.15</version>
</dependency>
```

Starta en PostgreSQL-server med Docker:

```bash
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=hemligt --name postgres-space postgres
```

```java
String url = "jdbc:postgresql://localhost:5432/space?user=postgres&password=hemligt";
```

---

### SQL Server — Docker

```xml
<dependency>
    <groupId>com.microsoft.sqlserver</groupId>
    <artifactId>mssql-jdbc</artifactId>
    <version>13.6.3.jre11</version>
</dependency>
```

```bash
docker run -d -p 1433:1433 \
  -e SA_PASSWORD=HemligtL0senord! \
  -e ACCEPT_EULA=Y \
  --name sqlserver-space \
  mcr.microsoft.com/mssql/server
```

```java
String url = "jdbc:sqlserver://localhost:1433;databaseName=space;user=sa;password=HemligtL0senord!;trustServerCertificate=true";
```

> **SQL Server:** kolumntypen `TEXT` heter `NVARCHAR(MAX)` i SQL Server.

> ⚠️ Bara SQLite är körd i boken. Beroenden och URL:er för MySQL, PostgreSQL och SQL Server är kontrollerade mot Maven Central (de går att hämta), men inte körda mot en server.

---

## Testa själv

Vill du köra exemplen behöver databasen tabellerna och lite data. Det här är setup-koden för SQLite, och hela programmet nedan:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

public class Space {
    record MerchantItem(String item, int price) {}

    public static void main(String[] args) throws SQLException {
        setup();
        pirateMethod();
        System.out.println(merchantMethod("Mamo"));
        wrongParameter();
    }

    // Piratmetoden: executeUpdate returnerar antalet rader som påverkades
    static void pirateMethod() throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db")) {
            String sql = "DELETE FROM SpaceShips WHERE Ship = ?";
            try (PreparedStatement ps = conn.prepareStatement(sql)) {
                ps.setString(1, "PirateShip");
                int rows = ps.executeUpdate();
                if (rows == 1) {
                    System.out.println("Bekräftat. Ett piratskepp mindre.");
                }
            }
        }
    }

    // Handlarmetoden: executeQuery ger en ResultSet som vi läser in i en lista
    static List<MerchantItem> merchantMethod(String merchant) throws SQLException {
        List<MerchantItem> items = new ArrayList<>();
        try (Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db");
             PreparedStatement ps = conn.prepareStatement("SELECT * FROM MerchantItems WHERE Merchant = ?")) {
            ps.setString(1, merchant);
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    items.add(new MerchantItem(rs.getString("Item"), rs.getInt("Price")));
                }
            }
        }
        return items;
    }

    // Fel parameterindex: i JDBC räknas parametrarna från 1
    static void wrongParameter() throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db");
             PreparedStatement ps = conn.prepareStatement("SELECT * FROM MerchantItems WHERE Merchant = ?")) {
            ps.setString(2, "Mamo");
        } catch (Exception e) {
            System.out.println(e);
        }
    }

    static void setup() throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:sqlite:Space.db");
             Statement s = conn.createStatement()) {
            s.executeUpdate("DROP TABLE IF EXISTS SpaceShips");
            s.executeUpdate("DROP TABLE IF EXISTS MerchantItems");
            s.executeUpdate("CREATE TABLE SpaceShips (Ship TEXT NOT NULL)");
            s.executeUpdate("INSERT INTO SpaceShips VALUES ('Kometen'), ('PirateShip')");
            s.executeUpdate("""
                    CREATE TABLE MerchantItems (
                        Merchant TEXT NOT NULL,
                        Item     TEXT NOT NULL,
                        Price    INTEGER
                    )
                    """);
            s.executeUpdate("""
                    INSERT INTO MerchantItems VALUES
                        ('Mamo', 'Hyperdriftskristall', 500),
                        ('Mamo', 'Snabbnudlar (12-pack)', 8),
                        ('Mamo', 'Gratisprov', 0),
                        ('Okänd handlare', 'Begagnad robotarm', 120)
                    """);
        }
    }
}
```

Körning:

```
Bekräftat. Ett piratskepp mindre.
[MerchantItem[item=Hyperdriftskristall, price=500], MerchantItem[item=Snabbnudlar (12-pack), price=8], MerchantItem[item=Gratisprov, price=0]]
java.lang.ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1
```

För MySQL och PostgreSQL byter du bara URL:en. För SQL Server byter du dessutom `TEXT` mot `NVARCHAR(MAX)`.

Handlarmetoden ger tre rader. Den sista är förstås ett gratisprov.
