---
title: AI-coder
description: "En enkel applikation som tar en uppgiftsbeskrivning på svenska och returnerar Java-kod. Systemprompten styr att AI:t alltid svarar med kod i rätt format."
parent: AI-exempel
nav_order: 20
---
# AI-coder: generera Java-kod från beskrivning

En enkel applikation som tar en uppgiftsbeskrivning på svenska och returnerar Java-kod. Systemprompten styr att AI:t alltid svarar med kod i rätt format.

## Idén

```
Beskrivning: "Skapa en record Person med name och age"
↓
AI genererar Java-kod
↓
Koden visas i konsolen (eller sparas till fil)
```

## Fullständigt exempel

```java
package ai;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Path;

public class CodeGenerator {
    private static final String MODEL = "claude-sonnet-5-5";
    private static final String SYSTEM_PROMPT = """
            Du är en Java-kodgenerator. Dina regler:
            1. Svara ALLTID med komplett kod som går att köra
            2. Koden ska följa Clean Code-principerna
            3. Skriv kommentarer på svenska
            4. Ta med package och import
            5. Inga förklaringar utanför koden, bara kod och korta kommentarer i den
            6. Använd moderna Java-funktioner (records, text blocks) när det passar
            """;

    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper mapper = new ObjectMapper();
    private final String apiKey;
    private final String apiUrl;

    public CodeGenerator(String apiKey, String apiUrl) {
        this.apiKey = apiKey;
        this.apiUrl = apiUrl;
    }

    public String generate(String description) throws IOException, InterruptedException {
        ObjectNode body = mapper.createObjectNode();
        body.put("model", MODEL);
        body.put("max_tokens", 2048);
        body.put("system", SYSTEM_PROMPT);
        body.putArray("messages").addObject()
                .put("role", "user")
                .put("content", "Generera Java-kod för: " + description);

        HttpRequest request = HttpRequest.newBuilder(URI.create(apiUrl))
                .header("x-api-key", apiKey)
                .header("anthropic-version", "2023-06-01")
                .header("content-type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(mapper.writeValueAsString(body)))
                .build();

        HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() != 200) {
            throw new IOException("HTTP " + response.statusCode() + ": " + response.body());
        }
        String text = mapper.readTree(response.body()).path("content").path(0).path("text").asText("");
        return stripCodeFence(text);
    }

    // AI:n brukar lägga koden i ett markdown-block. Vi plockar bort det.
    static String stripCodeFence(String text) {
        String trimmed = text.strip();
        if (trimmed.startsWith("```")) {
            int firstNewline = trimmed.indexOf('\n');
            int lastFence = trimmed.lastIndexOf("```");
            if (firstNewline > 0 && lastFence > firstNewline) {
                return trimmed.substring(firstNewline + 1, lastFence).strip();
            }
        }
        return trimmed;
    }

    public void generateAndSave(String description, Path file) throws IOException, InterruptedException {
        Files.writeString(file, generate(description));
        System.out.println("Kod sparad till " + file);
    }
}
```

## Använda den

```java
String apiKey = System.getenv("ANTHROPIC_API_KEY");
CodeGenerator generator = new CodeGenerator(apiKey, "https://api.anthropic.com/v1/messages");

System.out.println("Beskriv vad du vill ha för Java-kod:");
String description = new Scanner(System.in).nextLine();

System.out.println(generator.generate(description));
```

## Exempel på körning

Mot testservern, som svarar med ett kodblock:

```
Kod sparad till /tmp/Person4695988663797446849.java
public record Person(String name, int age) {}
```

Kodblocket i svaret (` ```java `) är bortplockat av `stripCodeFence`, så filen blir ren Java.

## Förbättringar att bygga vidare på

- Lägg till konversationshistorik för följdfrågor
- Döp filen efter klassnamnet i koden
- Validera att genererad kod kompilerar (`javac` eller `mvn compile`) innan du sparar den
- Läs koden innan du kör den. AI-genererad kod är din att stå för
