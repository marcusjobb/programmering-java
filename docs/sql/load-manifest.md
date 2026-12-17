---
title: "Lastmanifestet"
description: "Klasser till databasen: en klass per tabell, en handler som tar emot och returnerar objekt i stället för lösa värden."
parent: "SQL"
nav_order: 180
---

# Lastmanifestet — klasser till databasen

**Verktyg:** JDK 21, Maven, `org.xerial:sqlite-jdbc`

Besättningen på **Kometen** är tillbaka. Den här gången får de lära sig varför man skickar **objekt** till databasen i stället för en lång rad lösa värden.

> Det här bygger på [SQLite i Java](sqlite-in-code.md). Figurerna känner du igen från [SQL från Java — en rymdmanga](sql-from-code-space-manga.md).

| | | |
|---|---|---|
| ![Tetsu](images/manga/tetsu.jpg) | **Inspektör Tetsu** | tullinspektör, har aldrig blivit imponerad |
| ![Sora](images/manga/sora.jpg) | **Kapten Sora** | fattar besluten |
| ![Kenta](images/manga/kenta.jpg) | **Kenta** | ingenjör, skriver koden |
| ![Hoshi](images/manga/hoshi.jpg) | **Doktor Hoshi** | analytiker, ser felen först |
| ![Mamo](images/manga/mamo.jpg) | **Mamo** | handlare, äger förvånansvärt mycket av lasten |

## Kapitel 1 — Tullen

![Tetsu](images/manga/tetsu.jpg)

**Tetsu:** Fraktskeppet Kometen. Ert lastmanifest, tack. Varje låda: namn, vikt, ägare och pris.

![Sora](images/manga/sora.jpg)

**Sora:** Kenta! Vi behöver ett lastmanifest. I en databas. Nu!

## Kapitel 2 — Projektet

![Kenta](images/manga/kenta.jpg)

**Kenta:** Jag startar ett nytt projekt!

Skapa ett Maven-projekt som heter `SQLite_Lastmanifest` (se [SQLite i Java](sqlite-in-code.md#1-skapa-projektet)) och lägg till beroendet `org.xerial:sqlite-jdbc` i `pom.xml`:

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.55.0.0</version>
</dependency>
```

## Kapitel 3 — Lösa värden

![Kenta](images/manga/kenta.jpg)

**Kenta:** Lätt! En metod som tar namn, vikt, ägare och pris:

```java
public long addCargo(String name, int weight, String owner, int price)
```

```java
cargoHandler.addCargo("Hyperdriftskristall", 12, "Mamo", 500);
cargoHandler.addCargo("Snabbnudlar (12-pack)", 8, "Mamo", 180);
```

![Tetsu](images/manga/tetsu.jpg)

**Tetsu:** *höjer ett ögonbryn* Snabbnudlar som väger 8 kilo och kostar 180 credits?

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** *justerar glasögonen* Kenta. Du har bytt plats på vikt och pris.

Både `weight` och `price` är `int`, så kompilatorn kan inte se att de har bytt plats. Programmet kör, databasen sparar och ingen säger något, men datan är fel.

Ju fler parametrar en metod har, desto lättare är det att blanda ihop dem. Det blir också svårt att läsa anropet: vad betyder `8` och vad betyder `180`?

![Hoshi](images/manga/hoshi.jpg)

**Hoshi:** Varje låda är en sak med egenskaper. Ge den en klass.

## Kapitel 4 — Klassen `Cargo`

Lägg till en ny klass i projektet, `Cargo.java`.

```java
public class Cargo {
    private long id;
    private String name = "";
    private int weight;   // kg
    private String owner = "";
    private int price;    // credits

    public long getId() { return id; }
    public void setId(long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getWeight() { return weight; }
    public void setWeight(int weight) { this.weight = weight; }
    public String getOwner() { return owner; }
    public void setOwner(String owner) { this.owner = owner; }
    public int getPrice() { return price; }
    public void setPrice(int price) { this.price = price; }
}
```

Klassen har ett fält för varje kolumn i databastabellen, med getters och setters. Det är ingen slump: **en rad i tabellen motsvarar ett objekt i Java**.

- `id` är `long`, eftersom SQLite lagrar heltal som 64 bitar. Den sätts av databasen, inte av oss.
- `= ""` ger strängarna ett startvärde, så att de inte är `null`.
- Kommentarerna `// kg` och `// credits` talar om vilken enhet talen har. Det är exakt den informationen som saknades när Kenta skickade in lösa tal.

## Kapitel 5 — `CargoHandler`

Nu bygger vi handlern. Lägg till en ny klass, `CargoHandler.java`.

```java
public class CargoHandler implements AutoCloseable {
    private final String databaseFile;
    private Connection connection;

    public CargoHandler(String databaseFile) {
        this.databaseFile = databaseFile;
    }

    public void openConnection() throws SQLException {
        connection = DriverManager.getConnection("jdbc:sqlite:" + databaseFile);
    }
```

En konstruktor som tar filnamnet och en koppling som öppnas en gång och sparas i ett fält. Klassen implementerar `AutoCloseable`, så att `try (...)` kan stänga kopplingen åt oss.

### Tabellen

```java
    public void createTable() throws SQLException {
        try (Statement statement = connection.createStatement()) {
            statement.executeUpdate("""
                    CREATE TABLE IF NOT EXISTS cargo (
                        id     INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
                        name   TEXT    NOT NULL,
                        weight INTEGER NOT NULL,
                        owner  TEXT    NOT NULL,
                        price  INTEGER NOT NULL
                    )
                    """);
        }
    }
```

*Handlern* vet själv hur tabellen ska se ut. Det är handlerns jobb att känna till databasen, inte `Main`.

Jämför kolumnerna med klassen `Cargo`. Det är samma fem, i samma ordning.

### Spara ett objekt

![Kenta](images/manga/kenta.jpg)

**Kenta:** Okej, okej. Metoden tar en hel låda i stället.

```java
    public long addCargo(Cargo cargo) throws SQLException {
        String sql = "INSERT INTO cargo (name, weight, owner, price) VALUES (?, ?, ?, ?)";
        try (PreparedStatement ps = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, cargo.getName());
            ps.setInt(2, cargo.getWeight());
            ps.setString(3, cargo.getOwner());
            ps.setInt(4, cargo.getPrice());
            ps.executeUpdate();

            try (ResultSet keys = ps.getGeneratedKeys()) {
                keys.next();
                cargo.setId(keys.getLong(1));
            }
        }
        return cargo.getId();
    }
```

Metoden har nu **en** parameter i stället för fyra. Varje värde hämtas från objektet med namn: `getWeight()` är vikten och `getPrice()` är priset. Här går det inte att blanda ihop dem.

Precis som förut skickar vi värdena som parametrar (`?`), aldrig inklistrade direkt i SQL-strängen.

`RETURN_GENERATED_KEYS` ber databasen lämna tillbaka det id den valde, och `getGeneratedKeys()` läser det. Vi sparar det direkt i objektet. Efter anropet vet alltså objektet själv vilket id det har.

### Läsa tillbaka objekt

```java
    public List<Cargo> getAllCargo() throws SQLException {
        List<Cargo> manifest = new ArrayList<>();
        try (Statement statement = connection.createStatement();
             ResultSet rs = statement.executeQuery("SELECT id, name, weight, owner, price FROM cargo")) {
            while (rs.next()) {
                Cargo cargo = new Cargo();
                cargo.setId(rs.getLong(1));
                cargo.setName(rs.getString(2));
                cargo.setWeight(rs.getInt(3));
                cargo.setOwner(rs.getString(4));
                cargo.setPrice(rs.getInt(5));
                manifest.add(cargo);
            }
        }
        return manifest;
    }
```

Det här är vägen tillbaka: **varje rad blir ett nytt `Cargo`-objekt**, och alla objekt samlas i en `List<Cargo>`.

- Siffran i `getLong(1)`, `getString(2)` och så vidare är kolumnens plats i `SELECT`, räknat från 1. Därför skriver vi ut kolumnerna i `SELECT` i stället för `*`. Då vet vi exakt i vilken ordning de kommer.
- Läsmetoden måste matcha typen: `getLong` för `long`, `getInt` för `int` och `getString` för `String`.
- Metoden returnerar listan. `CargoHandler` skriver aldrig ut något själv.

## Kapitel 6 — Det nya manifestet

![Kenta](images/manga/kenta.jpg)

**Kenta:** Andra försöket!

```java
try (CargoHandler cargoHandler = new CargoHandler("kometen.db")) {
    cargoHandler.openConnection();
    cargoHandler.createTable();

    Cargo crystal = new Cargo();
    crystal.setName("Hyperdriftskristall");
    crystal.setWeight(12);
    crystal.setOwner("Mamo");
    crystal.setPrice(500);
    cargoHandler.addCargo(crystal);
```

Varje värde sätts med en metod som heter som egenskapen, så du ser direkt att 12 är vikten och 500 är priset.

```java
    Cargo noodles = new Cargo();
    noodles.setName("Snabbnudlar (12-pack)");
    noodles.setWeight(180);
    noodles.setOwner("Mamo");
    noodles.setPrice(8);
    cargoHandler.addCargo(noodles);

    System.out.println("Nudlarna fick id " + noodles.getId());
```

Efter `addCargo` har `noodles.getId()` fått ett värde. Det satte handlern dit.

```java
    for (Cargo cargo : cargoHandler.getAllCargo()) {
        System.out.println(cargo.getId() + ": " + cargo.getName() + ", " + cargo.getWeight()
                + " kg, " + cargo.getOwner() + ", " + cargo.getPrice() + " cr");
    }
}
```

`getAllCargo()` ger en lista med objekt, och vi loopar igenom den som vilken lista som helst. Det är `main` som bestämmer hur utskriften ska se ut.

## Kör programmet

```
Nudlarna fick id 2
1: Hyperdriftskristall, 12 kg, Mamo, 500 cr
2: Snabbnudlar (12-pack), 180 kg, Mamo, 8 cr
```

![Tetsu](images/manga/tetsu.jpg)

**Tetsu:** *läser* Rätt fält, rätt enheter. Manifestet är godkänt.

![Tetsu](images/manga/tetsu.jpg)

**Tetsu:** ...men varför väger tolv paket snabbnudlar 180 kilo?

![Mamo](images/manga/mamo.jpg)

**Mamo:** *redan på väg ut genom luftslussen* Fufufu...

> Utan raden som tar bort `kometen.db` före körning läggs lådorna in en gång till med id 3 och 4, eftersom filen finns kvar mellan körningarna. I testkörningen ovan raderades filen först.

## Före och efter

| | Lösa värden | Med klassen `Cargo` |
|---|---|---|
| Anrop | `addCargo("Snabbnudlar", 8, "Mamo", 180)` | `addCargo(noodles)` |
| Byter du plats på vikt och pris | märks det inte | går det inte, eftersom varje värde har ett namn |
| Läsa tillbaka | lösa värden ur en `ResultSet` | en `List<Cargo>` |
| En rad i tabellen | blir ingenting särskilt i Java | blir ett objekt |
