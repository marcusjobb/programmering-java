---
title: Anthropic API (Claude)
description: "Anthropics Messages API låter dig integrera Claude i din applikation. Anropet är ett vanligt HTTP POST med JSON."
parent: AI-API
nav_order: 10
---
# Anthropic API: anropa Claude från Java

Anthropics Messages API låter dig integrera Claude i din applikation. Anropet är ett vanligt HTTP POST med JSON.

## Förutsättningar

1. API-nyckel från console.anthropic.com
2. Nyckeln i en miljövariabel: `ANTHROPIC_API_KEY`
3. Jackson i din `pom.xml`:

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.18.2</version>
</dependency>
```

## Grundläggande anrop

```java
package ai;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class ClaudeClient {
    private static final String MODEL = "claude-sonnet-5-5";

    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper mapper = new ObjectMapper();
    private final String apiKey;
    private final String apiUrl;

    public ClaudeClient(String apiKey) {
        this(apiKey, "https://api.anthropic.com/v1/messages");
    }

    // Egen URL gör att vi kan peka klienten mot en testserver
    public ClaudeClient(String apiKey, String apiUrl) {
        this.apiKey = apiKey;
        this.apiUrl = apiUrl;
    }

    public String ask(String question, String systemPrompt) throws IOException, InterruptedException {
        ObjectNode body = mapper.createObjectNode();
        body.put("model", MODEL);
        body.put("max_tokens", 1024);
        if (!systemPrompt.isEmpty()) {
            body.put("system", systemPrompt);
        }
        ArrayNode messages = body.putArray("messages");
        messages.addObject().put("role", "user").put("content", question);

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

        JsonNode root = mapper.readTree(response.body());
        return root.path("content").path(0).path("text").asText("");
    }
}
```

Den andra konstruktorn tar en egen URL. Den behövs inte i produktion, men gör att du kan testa klienten mot en lokal testserver utan nyckel.

## Använda klienten

```java
String apiKey = System.getenv("ANTHROPIC_API_KEY");
if (apiKey == null) {
    throw new IllegalStateException("ANTHROPIC_API_KEY saknas");
}

ClaudeClient claude = new ClaudeClient(apiKey);

String answer = claude.ask(
        "Vad är skillnaden mellan List och Set?",
        "Du är en Java-lärare. Förklara kortfattat med kodexempel.");

System.out.println(answer);
```

## Request-strukturen

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "system": "Du är en hjälpsam assistent.",
  "messages": [
    { "role": "user",      "content": "Hej!" },
    { "role": "assistant", "content": "Hej! Hur kan jag hjälpa dig?" },
    { "role": "user",      "content": "Förklara CompletableFuture" }
  ]
}
```

`messages`-arrayen är hela konversationshistoriken. Skicka den med varje anrop för att bibehålla kontext (se [Chatbot](../examples/chatbot.md)).

## Response-strukturen

```json
{
  "id": "msg_01...",
  "type": "message",
  "role": "assistant",
  "content": [
    { "type": "text", "text": "Svaret från Claude..." }
  ],
  "model": "claude-sonnet-5-5",
  "usage": {
    "input_tokens":  25,
    "output_tokens": 187
  }
}
```

## Felhantering

Klienten kastar `IOException` med statuskoden när svaret inte är 200. Vill du särskilja felen kan du läsa koden i meddelandet, eller bygga en egen undantagsklass med fältet `statusCode`:

```java
try {
    System.out.println(claude.ask(question, ""));
} catch (IOException e) {
    if (e.getMessage().startsWith("HTTP 401")) {
        System.out.println("Ogiltig API-nyckel.");
    } else if (e.getMessage().startsWith("HTTP 429")) {
        System.out.println("Rate limit nått, försök igen om en stund.");
    } else {
        System.out.println("Anropet misslyckades: " + e.getMessage());
    }
}
```

Med `System.out.println("Fångade: " + e.getMessage())` i `catch` och en testserver som svarar 401 blir utskriften:

```
Fångade: HTTP 401: {"error":"invalid x-api-key"}
```

## Officiellt Java-SDK

Anthropic har också ett officiellt Java-SDK (`com.anthropic:anthropic-java` på Maven Central). Det finns, men koden på den här sidan är inte skriven mot det: vi bygger anropet själva för att du ska se vad som skickas över tråden. ⚠️ SDK:ets API är ej kontrollerat här, läs dess dokumentation innan du använder det.

## Aktuella modell-ID:n

Kontrollera aktuella modellnamn på docs.anthropic.com/en/docs/models, de uppdateras regelbundet.

## Vad som är kontrollerat

Koden kompilerar och körs med JDK 21. Den är körd mot en lokal testserver som svarar i samma format som API:et. Anrop mot det riktiga API:et är ej körda här.
