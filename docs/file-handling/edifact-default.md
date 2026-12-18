---
title: Edifact grundform
description: "Edifact är en internationell standard för elektroniskt datautbyte mellan företag. Så läser, skriver och skickar du den i grundform med Java."
author: Marcus Ackre Medina
parent: Filhantering
nav_order: 140
---
# Edifact grundform

Batman vill köpa en katt av Wonder Woman. Inte via en webbshop med kundvagn, utan så som företag har pratat med varandra sedan 1980-talet: ett kort, torrt meddelande som ser ut som om någon somnat på tangentbordet. Det är **Edifact** (Electronic Data Interchange for Administration, Commerce, and Transport), en internationell standard för datautbyte mellan system. Här tittar vi på grundformen, alltså den rena texten utan XML. [Edifact med XML](edifact-xml.md) kommer på nästa sida.

## TL;DR

Ett Edifact-meddelande består av **segment**. Ett segment slutar med `'`, delas i element med `+` och element delas i komponenter med `:`. I Java modellerar vi varje meddelande som en `record`, skriver det med `toEdifact()` och läser tillbaka det med en `EdifactFactory`.

## När du läst detta ska du kunna

- Läsa ett enkelt Edifact-meddelande och se vad segment, element och komponenter är.
- Modellera Köp, Betalning, Faktura och Kvitto som `record`-typer.
- Skriva och tolka meddelanden med `String.split` och en fabriksmetod.
- Skicka och ta emot Edifact som text över HTTP med `java.net.http.HttpClient`.

## Så ser det ut

Batman köper en katt:

```plaintext
NAD+BY+BAT123::91++Bruce Wayne+Wayne Manor, Gotham City'
BUY+Cat+1'
```

Läs det så här:

| Del | Betyder |
|-----|---------|
| `NAD` | Segmentets namn: en part (name and address) |
| `BY` | Rollen: köparen (buyer) |
| `BAT123::91` | Partens kod. `:` skiljer komponenterna åt |
| tomt mellan `++` | Ett element som hoppas över men ändå måste finnas med |
| `'` | Segmentet är slut |
| `BUY+Cat+1` | Själva raden: köp av 1 st `Cat` |

Och om Superman betalar en räkning:

```plaintext
NAD+BY+SUP789::91++Clark Kent+Fortress of Solitude, Metropolis'
PAY+50000'
```

## Fördelar och begränsningar

Grundformen är kompakt och snabb att skicka, och båda sidor vet exakt vad som gäller eftersom standarden är gemensam. Priset är att den är svår att läsa för ögat och att varje handelspartner gärna har sin egen tolkning av detaljerna. Skillnaden mot XML är ungefär som mellan ett telegram och ett brev.

Exemplen här är förenklade. Ett riktigt Edifact-meddelande ramas in av rubriksegment (`UNB`, `UNH` och `UNT`) och använder `?` för att skriva ut tecken som annars är skiljetecken. Vill du ta emot riktiga meddelanden från en handelspartner är det en bra idé att använda ett färdigt bibliotek i stället för att tolka texten själv.

## Modellen i Java

Ett meddelande är data som inte ska ändras när det väl är skickat. Det är precis vad en `record` är till för (mer om dem i [Records](../data-structures/records.md)). Först ett gränssnitt som alla meddelanden delar:

```java
public interface EdifactMessage {
    String toEdifact();
}
```

Parten Batman, Wonder Woman och alla de andra ska skriva ut sig själva på samma sätt, så den får en egen `record`. Den kan både skriva sitt `NAD`-segment och läsa det:

```java
public record Party(String code, String name, String address) {

    public String toSegment() {
        return "NAD+BY+" + code + "::91++" + name + "+" + address + "'";
    }

    public static Party fromSegment(String segment) {
        // "NAD+BY+BAT123::91++Bruce Wayne+Wayne Manor, Gotham City"
        String[] elements = segment.split("\\+");
        if (!elements[0].equals("NAD")) {
            throw new IllegalArgumentException("Väntade NAD, fick " + elements[0]);
        }

        String code = elements[2].split(":")[0];   // "BAT123::91" -> "BAT123"
        return new Party(code, elements[4], elements[5]);
    }
}
```

Sedan de fyra meddelandena. Belopp är `BigDecimal`, eftersom pengar aldrig ska vara `double`. `toPlainString()` ger alltid punkt som decimaltecken, oavsett vilket språk datorn är inställd på. (Sätt varje `record` i en egen fil, så som [Clean Code-reglerna](../clean-code/index.md) säger. Här står de tillsammans för att det ska gå fortare att läsa.)

```java
import java.math.BigDecimal;

public record Purchase(Party buyer, String product, int quantity) implements EdifactMessage {
    @Override
    public String toEdifact() {
        return buyer.toSegment() + "BUY+" + product + "+" + quantity + "'";
    }
}

public record Payment(Party payer, BigDecimal amount) implements EdifactMessage {
    @Override
    public String toEdifact() {
        return payer.toSegment() + "PAY+" + amount.toPlainString() + "'";
    }
}

public record Invoice(Party customer, BigDecimal totalAmount) implements EdifactMessage {
    @Override
    public String toEdifact() {
        return customer.toSegment() + "INV+" + totalAmount.toPlainString() + "'";
    }
}

public record Receipt(String transactionId, BigDecimal amountPaid) implements EdifactMessage {
    @Override
    public String toEdifact() {
        return "REC+" + transactionId + "+" + amountPaid.toPlainString() + "'";
    }
}
```

## Fabriken som läser meddelanden

När ett meddelande kommer in vet vi inte i förväg vad det är. Fabriken delar upp texten i segment och tittar på namnet på raden efter parten: `BUY`, `PAY` eller `INV`. Ett kvitto har ingen part och känns igen på att det börjar med `REC`.

```java
import java.math.BigDecimal;

public class EdifactFactory {

    public static EdifactMessage parse(String edifact) {
        // Varje segment slutar med ', så dela där.
        String[] segments = edifact.strip().split("'");
        if (segments.length == 0 || segments[0].isBlank()) {
            throw new IllegalArgumentException("Tomt meddelande");
        }

        String[] first = segments[0].split("\\+");
        if (first[0].equals("REC")) {
            return new Receipt(first[1], new BigDecimal(first[2]));
        }

        // Alla andra meddelanden börjar med en part (NAD) och fortsätter med själva raden.
        Party party = Party.fromSegment(segments[0]);
        String[] body = segments[1].strip().split("\\+");

        return switch (body[0]) {
            case "BUY" -> new Purchase(party, body[1], Integer.parseInt(body[2]));
            case "PAY" -> new Payment(party, new BigDecimal(body[1]));
            case "INV" -> new Invoice(party, new BigDecimal(body[1]));
            default -> throw new IllegalArgumentException("Okänt segment: " + body[0]);
        };
    }
}
```

`switch`-uttrycket gör att varje meddelandetyp får en egen rad, och `default` fångar allt vi inte känner igen. Att kasta ett `IllegalArgumentException` är bättre än att gissa. Mer om det i [Undantagshantering](../exceptions/index.md).

Prova hela vägen runt:

```java
Party bruce = new Party("BAT123", "Bruce Wayne", "Wayne Manor, Gotham City");

Purchase purchase = new Purchase(bruce, "Cat", 1);
System.out.println(purchase.toEdifact());
System.out.println(EdifactFactory.parse(purchase.toEdifact()));

try {
    EdifactFactory.parse("NAD+BY+X::91++A+B'ZZZ+1'");
} catch (IllegalArgumentException e) {
    System.out.println("Fel: " + e.getMessage());
}
```

Utskriften blir:

```plaintext
NAD+BY+BAT123::91++Bruce Wayne+Wayne Manor, Gotham City'BUY+Cat+1'
Purchase[buyer=Party[code=BAT123, name=Bruce Wayne, address=Wayne Manor, Gotham City], product=Cat, quantity=1]
Fel: Okänt segment: ZZZ
```

Eftersom en `record` jämför sina värden kan du också kontrollera att `EdifactFactory.parse(msg.toEdifact()).equals(msg)`. Det blir `true` för alla fyra meddelandena, och är ett billigt sätt att se att skriv och läs verkligen är varandras motsatser.

## Skicka och ta emot över HTTP

Handelspartnern har ett API som tar emot Edifact som ren text och kräver en nyckel i headern `apikey`. Det gör vi med `HttpClient` som följer med Java sedan version 11, så ingen extra dependency behövs (mer om HTTP i [REST](../api/rest.md)).

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class EdifactClient {
    private final HttpClient http = HttpClient.newHttpClient();
    private final String baseUrl;
    private final String apiKey;

    public EdifactClient(String baseUrl, String apiKey) {
        this.baseUrl = baseUrl;
        this.apiKey = apiKey;
    }

    public String send(EdifactMessage message) throws Exception {
        HttpRequest request = HttpRequest.newBuilder(URI.create(baseUrl + "/gamestore"))
                .header("Content-Type", "text/plain; charset=UTF-8")
                .header("apikey", apiKey)
                .POST(HttpRequest.BodyPublishers.ofString(message.toEdifact()))
                .build();

        HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
        checkStatus(response);
        return "Edifact sent!";
    }

    public EdifactMessage receive() throws Exception {
        HttpRequest request = HttpRequest.newBuilder(URI.create(baseUrl + "/gamestore"))
                .header("apikey", apiKey)
                .GET()
                .build();

        HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
        checkStatus(response);
        return EdifactFactory.parse(response.body());
    }

    // HttpClient kastar inte vid 4xx/5xx, så vi kontrollerar själva.
    private void checkStatus(HttpResponse<String> response) {
        if (response.statusCode() >= 400) {
            throw new IllegalStateException("Servern svarade " + response.statusCode());
        }
    }
}
```

Använd den så här. Adressen och nyckeln hör hemma i konfigurationen, inte i koden (se [Konfiguration och connection strings](../sql/configuration.md)):

```java
EdifactClient client = new EdifactClient("http://localhost:5099", "123abc");

System.out.println(client.send(purchase));
System.out.println(client.receive());
```

Jag körde den mot en liten lokal testserver (`com.sun.net.httpserver.HttpServer`, också med i JDK:n) som sparar det senaste meddelandet. Med rätt nyckel blev det:

```plaintext
Edifact sent!
Purchase[buyer=Party[code=BAT123, name=Bruce Wayne, address=Wayne Manor, Gotham City], product=Cat, quantity=1]
```

Med fel nyckel svarar servern `401`, och klienten kastar `IllegalStateException: Servern svarade 401`.

## Termer

| Term | Förklaring |
|------|------------|
| Edifact | Elektroniskt datautbyte mellan system |
| Segment | En rad i meddelandet, slutar med `'` |
| Element | En del av ett segment, avgränsad med `+` |
| Komponent | En del av ett element, avgränsad med `:` |
| Köp | Transaktion för att köpa något |
| Betalning | Transaktion för att betala något |
| Faktura | Begäran om betalning |
| Kvitto | Bekräftelse på betalning |
| Grundform | Traditionell form utan XML |

## Slutsats

Vad har vi lärt oss? Edifact ser ut som om någon somnat på tangentbordet, men varje tecken har sin plats. Till och med Batman måste följa formatet.

## Obligatorisk dad joke

Varför körde Flash aldrig fast i trafiken? För att han alltid hade en snabbfil!
