---
title: POJO och DTO
description: "Två vanliga begrepp för enkla dataklasser som du möter ofta i Java-projekt."
parent: Objektorienterad programmering (OOP)
nav_order: 170
---
# POJO och DTO

Två vanliga begrepp för "enkla dataklasser" som du möter ofta i Java-projekt.

## När du läst detta ska du kunna

- Förklara vad POJO och DTO är
- Skriva en enkel POJO- och DTO-klass
- Skilja dem från klasser med affärslogik
- Använda records som ett modernt alternativ
- Förklara overposting och varför varje operation får egna DTO:er för det som kommer in och det som går ut

## POJO — Plain Old Java Object

**POJO** (Plain Old Java Object) är en klass som inte ärver från något ramverk och inte beror på extern infrastruktur. Den innehåller data (fält med getters och setters) och eventuellt enkel logik.

Begreppet myntades i början av 2000-talet, när Java-världen tyckte att man var tvungen att ärva från ramverksklasser för att få något gjort. Ett POJO säger: "Jag är bara en vanlig klass."

```java
// POJO — en enkel klass utan koppling till databas, nätverk eller UI
public class Product {
    private int id;
    private String name;
    private double price;
    private boolean inStock;

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
    public boolean isInStock() { return inStock; }
    public void setInStock(boolean inStock) { this.inStock = inStock; }
}
```

JPA/Hibernate använder POJO-klasser för att mappa tabeller. Klassen vet ingenting om databasen, ramverket sköter det åt dig. Se [Properties och getters/setters](properties.md) för varför fälten är `private`.

## DTO — Data Transfer Object

**DTO** (Data Transfer Object) är ett designmönster: en klass vars enda syfte är att **flytta data** mellan lager i en applikation, till exempel från databas till API till klient.

En DTO är:
- Enkel: bara data, inga metoder med logik
- Anpassad: innehåller bara de fält som mottagaren behöver
- Fristående: inte kopplad till databasens modell

```java
// Domänklass — hela modellen i databasen
public class User {
    private int id;
    private String userName;
    private String passwordHash;   // skickas ALDRIG till klienten
    private String email;
    // konstruktor, getters och setters
}

// DTO — bara det klienten behöver se
public record UserDto(int id, String userName, String email) {
    public static UserDto from(User user) {
        return new UserDto(user.getId(), user.getUserName(), user.getEmail());
    }
}
```

`passwordHash` finns i domänklassen men saknas helt i `UserDto`: inte gömt, bara aldrig med från första början. Ingen risk att glömma en `@JsonIgnore` när fältet inte finns i den klass som faktiskt serialiseras.

## Varför använda DTO?

- **Säkerhet**: skicka aldrig känsliga fält (lösenord, interna ID:n) till klienten
- **Prestanda**: överför bara det som behövs, inte hela domänmodellen
- **Frikoppling**: API:ets svar förändras inte om du ändrar din databasmodell

## Records som DTO (Java 16)

> Records har en egen djupdykning: [Record i Java](../data-structures/records.md).

Sedan Java 16 skriver du en DTO som en `record`. Du får konstruktor, getters (utan `get`-prefix), `equals`, `hashCode` och `toString` gratis, och fälten är `final`.

```java
public record UserDto(int id, String userName, String email) { }

var dto = new UserDto(7, "kalle", "kalle@example.com");
System.out.println(dto);
System.out.println(dto.equals(new UserDto(7, "kalle", "kalle@example.com")));
```

Utskrift (körd med JDK 21):

```
UserDto[id=7, userName=kalle, email=kalle@example.com]
true
```

En record är perfekt för en DTO. Den är inte alltid rätt för en JPA-entitet, eftersom entiteter normalt ska ha en tom konstruktor och kunna ändras. Se [Records, class och enum](records-structs-classes.md) för jämförelsen.

## En DTO per operation — Request och Response

`UserDto` ovan skyddar det som går **ut** från API:et. Samma problem finns åt andra hållet: det som kommer **in**. Det är lätt att låta ett API ta emot entiteten direkt:

```java
// ❌ Entiteten tas emot direkt från klienten
@PostMapping("/users")
User create(@RequestBody User user) { ... }
```

Det ser oskyldigt ut, men JSON-biblioteket fyller i *alla* fält som finns i JSON:en. En klient kan alltså skicka:

```json
{
  "userName": "kalle",
  "email": "kalle@example.com",
  "passwordHash": "något-kalle-själv-hittat-på"
}
```

Det kallas **overposting** (eller *mass assignment*): klienten sätter fält som den aldrig borde få röra. Och eftersom metoden returnerar `user` skickas `passwordHash` dessutom tillbaka i svaret.

Lösningen är att varje operation får en egen DTO för det den **tar emot** (request) och det den **skickar tillbaka** (response):

```java
// Det klienten skickar för att skapa en användare
public record CreateUserRequest(String userName, String email, String password) { }

// Det klienten skickar för att ändra, e-post får inte ändras här
public record UpdateUserRequest(String userName) { }

// Det klienten får tillbaka
public record UserResponse(int id, String userName, String email) { }
```

Servern bygger själv entiteten av det som är tillåtet och returnerar bara en response-DTO:

```java
static User create(CreateUserRequest request) {
    // id och lösenordshash sätts av servern, aldrig av klienten
    return new User(1, request.userName(), "hash(" + request.password().length() + ")", request.email());
}

var saved = create(new CreateUserRequest("pelle", "pelle@example.com", "tolvtecken123"));
var response = new UserResponse(saved.getId(), saved.getUserName(), saved.getEmail());
System.out.println(response);   // UserResponse[id=1, userName=pelle, email=pelle@example.com]
```

(Hashen i exemplet är ett påhitt för att hålla koden kort. Använd ett riktigt bibliotek för lösenord.)

Varför det är värt de extra klasserna:

- **Ingen overposting**: fält som inte finns i request-DTO:n kan klienten inte sätta.
- **Olika regler per operation**: e-post får sättas när användaren skapas men inte ändras. Det syns direkt i typerna i stället för att gömmas i en `if`.
- **Validering per operation**: varje DTO kan ha sina egna regler (Bean Validation, till exempel `@NotBlank`).
- **Databasen läcker inte ut i API:t**: du kan byta namn på en kolumn i `User` utan att bryta klienterna.

**Namngivning:** `CreateUserRequest`/`UserResponse` och `CreateUserDto`/`UserDto` är båda vanliga. Välj en stil och håll fast vid den i hela projektet.

## POJO vs DTO — skillnaden

| | POJO | DTO |
|-|------|-----|
| **Syfte** | Representera ett domänobjekt | Flytta data mellan lager |
| **Logik** | Kan ha lite logik | Ingen logik |
| **Livstid** | Länge (används i hela appen) | Kort (skapas för en request/response) |
| **Källa** | Databasen, affärslagret | Domänklassen (mappas från den) |

Tänk på en DTO som ett paket: packa bara det mottagaren ska få. Lösenordet stannar hemma!

## Obligatorisk dad-joke

Varför gick DTO:n aldrig ut på en lång resa?

Den packade bara det den faktiskt behövde.
