---
title: Testa mot en databas med SQLite i minnet
description: "En riktig databas som är ny och tom för varje test, utan server och utan städning."
parent: Testa din kod
nav_order: 120
---

# Testa mot en databas med SQLite i minnet

Verkstaden tar emot brev. Barnen skriver, chatten svarar, och önskningen ska **sparas** så att nissarna vet vad som ska packas. Sparandet sker i en databas.

Hur testar du att sparandet fungerar? Ett unit test kan inte svara: där byter du databasen mot en låtsasdel och kollar bara att `add` anropades. Men går raden in på riktigt? Får den ett id? Kommer den ut i rätt ordning? Det vet bara en riktig databas.

## När du läst detta ska du kunna

- förklara varför `jdbc:sqlite::memory:` kräver en öppen anslutning
- bygga en `TestDatabase`-hjälpklass som ger varje test en ny, tom databas
- skriva ett integrationstest som kollar både "det sparades" och "ingenting sparades"

## TL;DR

- SQLite i minnet är en riktig databas utan server och utan filer att städa.
- Databasen lever bara så länge anslutningen är öppen: öppna den själv och håll den öppen under testet.
- JUnit 5 skapar en ny testklass per test, så ett fält med en ny `TestDatabase` ger varje test sin egen tomma databas. Du stänger den i en `@AfterEach`-metod.
- Låtsas bara det som lämnar processen (nätverk, AI, e-post). Resten är riktigt.

---

## Tre dåliga sätt att testa mot en databas

1. **Mot den riktiga databasen.** Testerna fyller din produktionsdata med skräp och går sönder när någon annan ändrar den.
2. **Mot en delad testdatabas på en server.** Testerna blir långsamma, och kör två personer samtidigt trampar de på varandras rader.
3. **Mot en databas som aldrig städas.** Test 2 går rött för att test 1 lämnade en rad kvar. Sådant får man leta efter länge.

Du vill ha en databas som är riktig nog (den kör faktiska SQL-frågor) men ny och tom för varje test.

## Valet: SQLite eller H2?

I Java finns två vanliga databaser som kan ligga i minnet: SQLite (via drivrutinen `sqlite-jdbc`) och **H2**. Här använder vi SQLite, eftersom sidan handlar om en riktig databas utan server och SQLite är den som också används i många andra sammanhang (mobilappar, små verktyg). H2 fungerar på samma sätt och är ofta förstahandsvalet i Java-världen, med en egen anslutningssträng (`jdbc:h2:mem:...`). Resonemanget nedan gäller båda. Vi använder JDBC direkt, utan JPA: det syns tydligare vad som händer, och sidans poäng är databasen, inte ramverket.

## Koden som ska testas

Ett önskemål, ett repository och en tjänst. Önskemålet är en `record`, för det är ett oföränderligt värde som bara läses ur databasen:

```java
public record Wish(int id, String child, String letter, String reply) {
}
```

```java
public class WishRepository {

    private final Connection connection;

    public WishRepository(Connection connection) {
        this.connection = connection;
    }

    public void add(String child, String letter, String reply) throws SQLException {
        String sql = "INSERT INTO wishes (child, letter, reply) VALUES (?, ?, ?)";
        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setString(1, child);
            statement.setString(2, letter);
            statement.setString(3, reply);
            statement.executeUpdate();
        }
    }

    public List<Wish> getAll() throws SQLException {
        String sql = "SELECT id, child, letter, reply FROM wishes ORDER BY id";
        List<Wish> wishes = new ArrayList<>();
        try (PreparedStatement statement = connection.prepareStatement(sql);
             ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                wishes.add(new Wish(rows.getInt("id"), rows.getString("child"),
                        rows.getString("letter"), rows.getString("reply")));
            }
        }
        return wishes;
    }
}
```

Och en tjänst som tar emot brevet, låter chatten svara och sparar resultatet:

```java
public interface ChatClient {
    String ask(String prompt);
}

public class ChatFailedException extends RuntimeException {
    public ChatFailedException(String message) {
        super(message);
    }
}

public class LetterService {

    private final ChatClient chat;
    private final WishRepository wishes;

    public LetterService(ChatClient chat, WishRepository wishes) {
        this.chat = chat;
        this.wishes = wishes;
    }

    public String handleLetter(String child, String letter) throws SQLException {
        if (child == null || child.isBlank()) {
            throw new IllegalArgumentException("Barnet måste ha ett namn");
        }

        String reply = chat.ask(letter);   // kastar ChatFailedException om tjänsten ligger nere

        wishes.add(child.trim(), letter, reply);
        return reply;
    }
}
```

## SQLite i minnet

**SQLite** är en databas som inte behöver någon server. Den kan dessutom ligga helt i minnet (RAM) och försvinner när anslutningen stängs. Anslutningssträngen:

```
jdbc:sqlite::memory:
```

Haken: varje anslutning får sin *egen* tomma databas, och den lever bara så länge anslutningen är öppen. Öppnar koden en ny anslutning för varje anrop ser den en annan, tom databas. Därför öppnar du anslutningen själv, håller den öppen under hela testet och skickar in den till repositoryt:

```java
public final class TestDatabase implements AutoCloseable {

    private final Connection connection;

    public TestDatabase() {
        try {
            // Databasen lever så länge anslutningen är öppen
            connection = DriverManager.getConnection("jdbc:sqlite::memory:");
            try (Statement statement = connection.createStatement()) {
                statement.execute("""
                        CREATE TABLE wishes (
                            id INTEGER PRIMARY KEY AUTOINCREMENT,
                            child TEXT NOT NULL,
                            letter TEXT NOT NULL,
                            reply TEXT NOT NULL
                        )""");
            }
        } catch (SQLException e) {
            throw new IllegalStateException("Kunde inte skapa testdatabasen", e);
        }
    }

    public Connection connection() {
        return connection;
    }

    @Override
    public void close() throws SQLException {
        connection.close();
    }
}
```

Till skillnad från EF Core i C#-boken bygger inget ramverk tabellerna åt dig här: du skriver `CREATE TABLE` själv. Det är mer text, men du ser exakt vad som finns. `close()` stänger anslutningen, och då försvinner hela databasen.

Beroendet i `pom.xml`, med den version vi körde (ej nyare kontrollerad):

```xml
<dependency>
  <groupId>org.xerial</groupId>
  <artifactId>sqlite-jdbc</artifactId>
  <version>3.55.0.0</version>
</dependency>
```

Drivrutinen innehåller själva SQLite, så det finns inget extra att installera på din dator eller i CI. (Är det bara testerna som använder den hör den hemma med `<scope>test</scope>`.)

## En ny databas för varje test

JUnit 5 skapar en **ny instans av testklassen för varje testmetod**. Då ger fältet `private final TestDatabase db = new TestDatabase();` varje test sin egen tomma databas. Till skillnad från xUnit i C# städar JUnit inte automatiskt åt dig bara för att fältet är `AutoCloseable`, så du stänger den själv i en `@AfterEach`:

```java
class LetterIntegrationTest {

    private final TestDatabase db = new TestDatabase();
    private final FakeChatClient chat = new FakeChatClient();   // bara chatten är en låtsasdel: den lämnar processen

    private LetterService createService() {
        return new LetterService(chat, new WishRepository(db.connection()));
    }

    @AfterEach
    void tearDown() throws SQLException {
        db.close();
    }
```

Titta på vad som är riktigt och vad som är låtsas. **Riktigt:** `LetterService`, `WishRepository`, JDBC och SQLite. **Låtsas:** bara chatten, för den är den enda delen som lämnar huset (nätverk, kostnad, slump). Tumregel: *låtsas bara det som lämnar processen.*

Låtsasdelen är en liten hjälpklass:

```java
public class FakeChatClient implements ChatClient {

    public String answer = "Ho ho ho!";
    public boolean isDown;

    @Override
    public String ask(String prompt) {
        if (isDown) {
            throw new ChatFailedException("tjänsten ligger nere");
        }
        return answer;
    }
}
```

## Testerna

Ett brev som får ett bra svar ska hamna i databasen:

```java
@Test
void handleLetter_goodAnswer_isSavedInTheDatabase() throws SQLException {
    chat.answer = "God jul, Greta!";
    LetterService service = createService();

    String reply = service.handleLetter("Greta", "Jag vill ha ett tåg");

    assertEquals("God jul, Greta!", reply);
    List<Wish> saved = new WishRepository(db.connection()).getAll();
    assertEquals(1, saved.size());
    assertEquals("Greta", saved.get(0).child());
    assertEquals("God jul, Greta!", saved.get(0).reply());
}
```

Minst lika viktigt: när chatten misslyckas ska **ingenting** sparas.

```java
@Test
void handleLetter_chatFails_savesNothing() throws SQLException {
    chat.isDown = true;
    LetterService service = createService();

    assertThrows(ChatFailedException.class, () -> service.handleLetter("Greta", "Hej"));

    assertTrue(new WishRepository(db.connection()).getAll().isEmpty());
}
```

Det testet går inte att skriva på något bra sätt med en låtsas-databas. Med en riktig databas kan du *titta efter* vad som faktiskt finns där.

Och ordningen, som ett vanligt test för "flera rader":

```java
@Test
void handleLetter_twoLetters_areKeptInOrder() throws SQLException {
    LetterService service = createService();

    service.handleLetter("Greta", "Första brevet");
    service.handleLetter("Olle", "Andra brevet");

    List<Wish> saved = new WishRepository(db.connection()).getAll();
    assertEquals(List.of("Greta", "Olle"), saved.stream().map(Wish::child).toList());
}
```

Alla tre testerna (och ett fjärde för tomt namn, se övning 2) gick gröna när vi körde dem med JUnit 5.11.4 och `mvn test`.

## Vad får du, och vad kostar det?

| Fördel | Pris |
|---|---|
| Du testar att SQL:en och tabellerna faktiskt fungerar | Långsammare än unit tests (men oftast bråkdelar av en sekund) |
| Ingen server, ingen städning | SQLite beter sig inte exakt som PostgreSQL, MySQL eller SQL Server |
| Varje test är isolerat | Du måste hålla anslutningen öppen (lätt att glömma) |

SQLite i minnet är ett bra *första* integrationstest. Vill du vara helt säker på att koden fungerar mot just din produktionsdatabas finns **Testcontainers**: en riktig databas i Docker, bara under testet. Det täcks inte här, men det är bra att känna till namnet.

## Proffsens tips

Ge testdatabasen en egen hjälpklass (som `TestDatabase`) så att varje test bara behöver en rad. Och glöm inte kontrollerna åt andra hållet: skriv alltid ett test för "tom databas" och ett för "det gick fel, så ingenting sparades". Det är där riktiga buggar bor.

Liknelsen: en testdatabas i minnet är en snöglob du skakar fram för varje test. Ny snö, ny scen, och när testet är klart ställer du tillbaka den på hyllan.

## Nästa steg

- Grunden finns i [Integrationstester](integration-tests.md).
- Testdatabasen kan köras i [din CI-pipeline](tests-in-ci.md) utan att något extra behöver installeras.

## Övningar

1. 🟢 Ändra `WishRepository` så att den öppnar en egen anslutning med `DriverManager.getConnection("jdbc:sqlite::memory:")` i varje metod, i stället för att få in en. Kör testerna. Vad säger felmeddelandet? Ändra tillbaka.

   <details>
   <summary>Lösningsförslag</summary>

   Felet är `no such table: wishes`. Varje ny in-memory-anslutning får sin egen tomma databas, och den som skapade tabellen är en annan anslutning.

   </details>
2. 🟢 Skriv ett test: `handleLetter` med tomt namn ska kasta `IllegalArgumentException` och inte spara något.
3. 🟡 Lägg till `getByChild(String child)` i repositoryt. Skriv först ett test med tre brev från två barn, och implementera sedan metoden.
