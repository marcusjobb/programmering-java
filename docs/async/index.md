---
title: Asynkron
description: "Trådar och samtidighet i Java: att göra flera saker på en gång."
author: Marcus Ackre Medina
parent: Java
nav_order: 140
has_children: true
---
# Asynkron

Står du och stirrar på ett program som hänger sig? Då behöver det lära sig att göra två saker samtidigt. Vi tar det med en nypa Göteborgshumor.

## En snabb förklaring för de ivriga

Känner du till den där känslan när du väntar på något spännande? Som när du sitter på en Göteborgsspårvagn och väntar på att något magiskt ska hända, men det känns som att tiden står stilla? Asynkrona metoder är precis som ett snabbt och smidigt spårvagnsbyte! De låter oss köra flera metoder samtidigt utan att blockera huvudtråden, vilket ger en omedelbar och responsiv upplevelse för användaren.

## Utforska asynkrona metoder

Låt oss ta oss tid att förstå vad asynkrona metoder faktiskt är och hur de fungerar i Java. Traditionellt sett skulle en metod blockera huvudtråden i applikationen tills dess att metoden var klar. Detta kan göra applikationen seg och långsam, vilket inte är kul för någon. Men med asynkrona metoder i Java behöver vi inte vänta på att en metod ska avslutas innan vi fortsätter med andra operationer. Istället kan vi använda gränssnittet `Runnable` tillsammans med en `Thread` för att köra kod asynkront.

En `Runnable` beskriver jobbet som ska göras. När du lämnar den till en `Thread` och anropar `start()` körs jobbet i en egen tråd, medan resten av programmet fortsätter. Behöver du vänta in resultatet anropar du `join()`. Precis som att hoppa på en spårvagn och se flera sevärdheter på en och samma gång!

## När ska man använda asynkrona metoder?

Att använda asynkrona metoder är som att använda superkrafter för att optimera applikationens responsivitet och prestanda. De är perfekta när vi vill kommunicera med andra system, API:er eller hantera tunga beräkningar. Tänk dig att du är en programmerings-superhjälte som samarbetar med andra superhjältar för att rädda världen! Asynkrona metoder ger dig förmågan att utföra flera operationer samtidigt och göra applikationen snabbare och smidigare.

## Fördelar och begränsningar

Precis som i den spännande världen av superhjältar finns det både fördelar och begränsningar med asynkrona metoder. Låt oss utforska dem!

### Fördelar:

1. **Responsivitet**: Genom att använda asynkrona metoder kan du undvika att blockera huvudtråden och ge användarna en snabb och responsiv upplevelse, precis som när en spårvagn kommer direkt när du behöver den!

2. **Parallellism**: Tänk dig att du har superkrafter för att multiplicera dig själv och utföra flera uppgifter samtidigt. Det är precis vad asynkrona metoder gör! De låter dig utnyttja flera processorkärnor och förbättra prestanda och genomströmning i applikationen.

3. **Kodförenkling**: Att vara en programmerings-superhjälte innebär att du vill ha en ren och snygg kod. Asynkrona metoder gör det möjligt att förenkla kodstrukturen och göra koden mer läsbar och begriplig för alla som kikar på den.

4. **Förbättrad skalbarhet**: En riktig superhjälte vet hur man hanterar hög trafik och arbetsbelastning. Asynkrona metoder möjliggör parallell exekvering av operationer, vilket kan förbättra skalbarheten i applikationen och göra den redo för alla utmaningar som kommer dess väg!

### Begränsningar:

1. **Komplexitet**: Som en mästarkodare vet du att med stora krafter kommer stort ansvar. Asynkron programmering kan vara mer komplex än synkron programmering, särskilt när det gäller att hantera fel och synkronisering mellan olika operationer. Men misströsta inte! Med övning blir du en expert på att hantera komplexitet som den mästare du är!

2. **Ökad CPU-användning**: Att använda asynkrona metoder kan göra applikationen snabbare, men det kan också resultera i en ökad CPU-användning på grund av överhead för att starta och hantera nya trådar eller arbetsenheter. Se till att du använder dina superkrafter med omsorg för att undvika onödig resursanvändning.

3. **Felhantering**: Att hantera fel i asynkrona metoder kan vara en utmaning, särskilt när flera operationer körs samtidigt. Men oroa dig inte! Med din superhjältestatus kommer du att lära dig att hantera fel på ett elegant sätt och säkerställa att din applikation fungerar felfritt.

## Användningsområden

Som en äkta Java-superhjälte är det viktigt att veta var och när du ska använda dina asynkrona superkrafter. Här är några exempel på användningsområden för asynkrona metoder:

1. **Webbapplikationer**: När du kommunicerar med webbtjänster och API:er kan du använda asynkrona metoder för att göra anrop och hämta data på ett effektivt sätt utan att hindra användarna från att njuta av en responsiv upplevelse.

2. **Databashantering**: Som en mästerlig datahanterare kan du använda asynkrona metoder för att parallellt hämta och uppdatera data från flera källor samtidigt. Detta gör att du kan spara tid och optimera prestanda i din applikation!

## Exempelkod - Superhjältens asynkrona anrop (Java)

Nu när du känner dig som en riktig Java-superhjälte, låt oss titta på ett exempel på hur du kan använda dina asynkrona superkrafter i Java:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.URL;
import java.net.URLConnection;
import java.util.concurrent.CompletableFuture;

public class SuperHeroAsync {
    public static CompletableFuture<String> getAsync(String url) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                URL website = new URL(url);
                URLConnection connection = website.openConnection();
                BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                StringBuilder response = new StringBuilder();
                String inputLine;
                while ((inputLine = in.readLine()) != null)
                    response.append(inputLine);
                in.close();
                return response.toString();
            } catch (IOException e) {
                e.printStackTrace();
                return null;
            }
        });
    }

    public static void main(String[] args) {
        CompletableFuture<String> result = getAsync("https://www.example.com");
        try {
            System.out.println(result.get());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Denna kod gör ett asynkront HTTP GET-anrop till "https://www.example.com" med hjälp av din egen magiska superkraft `getAsync`. Resultatet skrivs ut på konsolen när det är klart. Nu är du redo att använda dina asynkrona superkrafter för att göra applikationen snabbare och smidigare!

Notera att `result.get()` i `main` väntar tills svaret är klart. Det är okej i ett litet exempel, men i riktig kod vill du kedja vidare med `thenApply` och `thenAccept` i stället för att blockera. Se [Threading och ExecutorService](threading.md) för mer om `CompletableFuture`.

## Det moderna sättet: HttpClient

Sedan Java 11 finns `java.net.http.HttpClient`, som är asynkron från början och slipper `URLConnection`:

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.concurrent.CompletableFuture;

public class AsyncHttp {
    public static void main(String[] args) {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder(URI.create("https://www.example.com")).build();

        CompletableFuture<String> text = client
                .sendAsync(request, HttpResponse.BodyHandlers.ofString())
                .thenApply(HttpResponse::body);

        System.out.println("Anropet är skickat, main kan göra annat under tiden...");
        System.out.println(text.join().trim());
    }
}
```

`sendAsync` returnerar direkt med en `CompletableFuture`, och `thenApply` beskriver vad som ska hända när svaret kommer. `join()` väntar in resultatet i slutet. Det är samma tanke som `await` i andra språk: starta jobbet, gör något annat, hämta svaret när du behöver det. Exemplet är kört med JDK 21, mot en lokal webbserver.

## Slutsats

Vad har vi lärt oss? Låt inte huvudtråden stå och vänta på spårvagnen. Och glöm inte: fler trådar betyder också fler ställen där det kan bli tokigt.

## Termtabell

- **Asynkrona metoder**: Metoder som låter oss köra flera operationer samtidigt utan att blockera huvudtråden, vilket ger en responsiv applikation.
- **Responsivitet**: Förmågan hos en applikation att snabbt svara på användarinteraktioner och händelser, precis som när spårvagnen kommer direkt när du behöver den!
- **Parallellism**: Exekvering av flera operationer samtidigt för att utnyttja flera processorkärnor och förbättra prestanda, precis som när du använder dina superkrafter för att multiplicera dig själv!
- **Skalbarhet**: Förmågan hos en applikation att hantera en ökad arbetsbelastning och trafik utan att försämra prestanda och responsivitet, precis som en äkta superhjälte som hanterar alla utmaningar som kommer dess väg!

## Obligatorisk Dad-joke

Varför gillar Java-utvecklare att gå på fotbollsmatcher?

För att de älskar att se sina favoritlag "kod"a en "vinst"!
