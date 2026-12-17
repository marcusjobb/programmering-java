---
title: Testa kod som pratar med internet
description: "Så testar du en klass som anropar ett API utan internet och utan API-nyckel: mocka interfacet för din egen logik, och låt HttpClient prata med en liten testserver på din egen dator för att testa själva anropet."
parent: Testa din kod
nav_order: 52
---

# Testa kod som pratar med internet

Du bygger en liten filmtipsare. Användaren skriver "skräck", och appen ska visa de bästa träffarna ur ett film-API.

Det är lockande att skriva testet så här: anropa det riktiga API:et och kontrollera att en viss film finns med. Men då kräver varje test en API-nyckel och internet, det går långsamt, och det blir rött den dag API:et har driftstopp eller någon ändrar ett betyg. Testet visar då att *API:et* ändrats, inte att *din kod* är trasig.

Lösningen är att byta ut API:et mot en låtsasversion. Filmerna och betygen nedan är påhittade, inga riktiga siffror.

## När du läst detta ska du kunna

- Gömma ett API bakom ett interface och testa din egen logik mot en mock.
- Testa själva HTTP-anropet utan internet genom en testserver på `localhost`.
- Veta vad en mock inte kan visa.

## TL;DR

- Din logik testas mot en mock av ett interface.
- Klassen som pratar med nätet testas mot en liten testserver som bor i testet.
- En mock visar bara att *din* kod gör rätt mot det du *tror* att API:et svarar.

---

## Steg 1: göm API:et bakom ett interface

```java
package http;

public record Movie(String title, String releaseDate, double voteAverage) {
}
```

```java
package http;

import java.util.List;

public interface MovieApi {
    List<Movie> search(String query);
}
```

Resten av appen vet bara om `MovieApi`. Att det är ett särskilt API bakom är en detalj. `releaseDate` kan saknas, och då är den `null`.

## Steg 2: koden vi vill testa

Logiken är vår egen: bara filmer med betyg 7 eller mer, bäst först, högst tre stycken.

```java
public class MovieTipService {

    private static final double MINIMUM_RATING = 7.0;

    private final MovieApi api;

    public MovieTipService(MovieApi api) {
        this.api = api;
    }

    public List<String> getTips(String query) {
        if (query == null || query.isBlank()) {
            return List.of();
        }

        return api.search(query).stream()
            .filter(m -> m.voteAverage() >= MINIMUM_RATING)
            .sorted(Comparator.comparingDouble(Movie::voteAverage).reversed())
            .limit(3)
            .map(m -> String.format(Locale.ROOT, "%s (%s) betyg %.1f", m.title(), year(m), m.voteAverage()))
            .toList();
    }

    private static String year(Movie movie) {
        String date = movie.releaseDate();
        return date == null || date.isEmpty() ? "okänt år" : date.substring(0, 4);
    }
}
```

Lägg märke till `Locale.ROOT` i `String.format`. Utan den skriver en dator med svenska inställningar `7,9` med komma, och en dator med engelska inställningar `7.9` med punkt. Ett test som beror på vilken dator det körs på är ett flaky test, så vi bestämmer själva.

## Steg 3: mocka med Mockito

```java
class MovieTipServiceTest {

    private final MovieApi api = mock(MovieApi.class);

    @Test
    void getTipsKeepsOnlyGoodMoviesBestFirst() {
        when(api.search("skräck")).thenReturn(List.of(
            new Movie("Backrooms", "2026-05-29", 7.1),
            new Movie("Dålig uppföljare", "2027-01-01", 5.4),
            new Movie("Obsession", "2026-05-15", 7.9)));
        var service = new MovieTipService(api);

        var tips = service.getTips("skräck");

        assertEquals(List.of("Obsession (2026) betyg 7.9", "Backrooms (2026) betyg 7.1"), tips);
    }

    @Test
    void getTipsMissingReleaseDateSaysUnknownYear() {
        when(api.search("x")).thenReturn(List.of(new Movie("Obsession", null, 9.0)));
        var service = new MovieTipService(api);

        var tips = service.getTips("x");

        assertEquals(List.of("Obsession (okänt år) betyg 9.0"), tips);
    }

    @Test
    void getTipsEmptyQueryNeverCallsTheApi() {
        var service = new MovieTipService(api);

        var tips = service.getTips("  ");

        assertTrue(tips.isEmpty());
        verify(api, never()).search(anyString());
    }

    @Test
    void getTipsAsksTheApiExactlyOnce() {
        when(api.search("backrooms")).thenReturn(List.of());
        var service = new MovieTipService(api);

        service.getTips("backrooms");

        verify(api, times(1)).search("backrooms");
    }
}
```

Läs första testet som en berättelse. API:et svarar med Backrooms (7,1), en dålig uppföljare (5,4) och Obsession (7,9). Vi förväntar oss att den dåliga filmen sorteras bort och att Obsession hamnar före Backrooms.

Det tredje testet visar den andra halvan av en mock: `never()`. Vi bevisar att appen inte ens *ringer* API:et när sökrutan är tom. Det sparar anrop, och i en riktig app pengar.

## Steg 4: den riktiga klassen

Den här klassen är den enda som vet om internet. Den använder Javas egen `java.net.http.HttpClient`. JDK har inget inbyggt bibliotek för JSON, så vi lånar `jackson-databind`, som du lägger till i `pom.xml`:

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.18.2</version>
</dependency>
```

```java
public class TmdbMovieApi implements MovieApi {

    private final HttpClient http;
    private final URI baseUri;
    private final ObjectMapper json = new ObjectMapper();

    public TmdbMovieApi(HttpClient http, URI baseUri) {
        this.http = http;
        this.baseUri = baseUri;
    }

    @Override
    public List<Movie> search(String query) {
        URI url = baseUri.resolve("search/movie?query=" + URLEncoder.encode(query, StandardCharsets.UTF_8));
        HttpRequest request = HttpRequest.newBuilder(url).GET().build();

        try {
            HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
            JsonNode results = json.readTree(response.body()).get("results");

            List<Movie> movies = new ArrayList<>();
            for (JsonNode m : results) {
                JsonNode date = m.get("release_date");
                movies.add(new Movie(
                    m.get("title").asText(),
                    date == null || date.isNull() ? null : date.asText(),
                    m.get("vote_average").asDouble()));
            }
            return movies;
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Anropet avbröts", e);
        }
    }
}
```

Svaret har en lista som heter `results`, och varje film har bland annat `title`, `release_date` och `vote_average`. `release_date` kan vara `null`. Jackson tolkar JSON-`null` som ett särskilt objekt, och `asText()` på det ger den *texten* `"null"`, så vi kollar `isNull()` själva. Annars hade tipstjänsten skrivit "(null)" i stället för "okänt år".

`HttpClient.send` kastar `IOException` och `InterruptedException`, två kontrollerade undantag. Vi packar in dem så att interfacet `MovieApi` slipper `throws`. Vid `InterruptedException` återställer vi trådens avbrottsflagga med `Thread.currentThread().interrupt()`, vilket är rutin i Java.

## Steg 5: testa även den, utan internet

Hur testar vi `TmdbMovieApi` utan att ringa det riktiga API:et? Här skiljer sig Java från en del andra språk: `HttpClient` har ingen krok där du kan byta ut själva anropet mot ett låtsas. I stället gör vi tvärtom. Vi låter den riktiga `HttpClient` ringa, men till en **testserver som bor i testet**, på din egen dator. JDK har en liten webbserver inbyggd, `com.sun.net.httpserver.HttpServer`, så det krävs inget extra beroende:

```java
// En låtsas-webbserver: svarar alltid med samma JSON och bor bara på din egen dator.
final class StubHttpServer implements AutoCloseable {

    private final HttpServer server;
    private volatile String lastRequest;

    StubHttpServer(String json) throws IOException {
        server = HttpServer.create(new InetSocketAddress(InetAddress.getLoopbackAddress(), 0), 0);
        server.createContext("/", exchange -> {
            lastRequest = exchange.getRequestURI().toString();
            byte[] body = json.getBytes(StandardCharsets.UTF_8);
            exchange.getResponseHeaders().add("Content-Type", "application/json");
            exchange.sendResponseHeaders(200, body.length);
            exchange.getResponseBody().write(body);
            exchange.close();
        });
        server.start();
    }

    URI baseUri() {
        return URI.create("http://localhost:" + server.getAddress().getPort() + "/3/");
    }

    String lastRequest() {
        return lastRequest;
    }

    @Override
    public void close() {
        server.stop(0);
    }
}
```

Porten `0` betyder "ta vilken port som helst som är ledig". Då krockar inte testerna med något annat som körs på datorn, och `baseUri()` ger den port vi fick. Servern svarar bara på adresser som börjar på `/3/`, precis som det riktiga API:et, och sparar vilken adress den fick så att testet kan titta efteråt.

```java
class TmdbMovieApiTest {

    private static final String JSON = """
        {"page":1,"results":[
          {"title":"Backrooms","release_date":"2026-05-29","vote_average":7.6},
          {"title":"Obsession","release_date":null,"vote_average":0.0}
        ]}
        """;

    @Test
    void searchParsesTitleDateAndRating() throws IOException {
        try (var server = new StubHttpServer(JSON)) {
            var api = new TmdbMovieApi(HttpClient.newHttpClient(), server.baseUri());

            var movies = api.search("backrooms");

            assertEquals(new Movie("Backrooms", "2026-05-29", 7.6), movies.get(0));
            assertNull(movies.get(1).releaseDate());
        }
    }

    @Test
    void searchEscapesTheQuery() throws IOException {
        try (var server = new StubHttpServer(JSON)) {
            var api = new TmdbMovieApi(HttpClient.newHttpClient(), server.baseUri());

            api.search("the backrooms & co");

            assertEquals("/3/search/movie?query=the+backrooms+%26+co", server.lastRequest());
        }
    }
}
```

`try (...)` stänger servern när testet är klart, även om det blir rött. Nu testas att vi läser JSON rätt (inklusive `null`-datumet) och att sökordet kodas korrekt i adressen: mellanslag blir `+` och `&` blir `%26`, så att `&` inte tolkas som början på en ny parameter. Fortfarande utan internet och utan nyckel. Servern lyssnar bara på din egen dator.

Det finns andra sätt. Bibliotek som WireMock och OkHttp:s `MockWebServer` är gjorda för just det här och kan mer, men de ingår inte i den här boken och är inte provkörda här. Och du kan förstås mocka `HttpClient` med Mockito. Då testar du dock mest att du ställt in mocken rätt, så vi väljer testservern.

## Stub, fake och mock här

| Typ | Vad den gör | Här |
|---|---|---|
| **Stub** | svarar med färdiga värden | `StubHttpServer`, och `thenReturn(...)` |
| **Mock** | svarar *och* kontrollerar hur den anropades | `never()`, `verify(api, times(1))` |
| **Fake** | en enklare men fungerande version | ett repository i minnet |

Se [Testdubbletter](test-doubles.md) för hela bilden.

## Trade-offs

- **Bra:** snabba, stabila tester som inte kräver internet eller nyckel.
- **Mindre bra:** en mock visar bara att *din* kod gör rätt mot det du *tror* att API:et svarar. Ändrar API:et formatet märker du det inte. Därför behövs också ett fåtal integrationstester mot det riktiga API:et, till exempel ett per dag i CI.
- **Mocka inte allt.** Mocka det som är långsamt, osäkert eller kostar pengar. Mocka inte din egen enkla logik.

Vill du prova mot det riktiga API:et behöver du en egen nyckel. Lägg den i en miljövariabel och skicka den i `Authorization`-huvudet på din förfrågan. **Aldrig i koden, aldrig i git.** Testerna ovan behöver ingen nyckel alls, och det är poängen.

## Vidare

- [Mockning med Mockito](mocking.md)
- [Dolda beroenden: tid och slump](hidden-dependencies.md)
