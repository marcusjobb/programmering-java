---
title: Chatbot
description: "En chatbot skickar hela konversationshistoriken med varje anrop. Det gör att AI:t \"minns\" vad som sagts tidigare i samma session."
parent: AI-exempel
nav_order: 10
---
# Chatbot: konversation med minne

En chatbot skickar hela konversationshistoriken med varje anrop. Det gör att AI:t "minns" vad som sagts tidigare i samma session.

## Hur det fungerar

```
Användare: "Hej, jag heter Anna"
AI:        "Hej Anna! Vad kan jag hjälpa dig med?"
Användare: "Vad heter jag?"
AI:        "Du heter Anna."   ← AI:t minns, för vi skickade historiken
```

Utan historiken vet AI:t inte vad du hette.

## Fullständigt exempel

```java
package ai;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.ArrayList;
import java.util.List;

public class Chatbot {
    record Message(String role, String content) {}

    private static final String MODEL = "claude-haiku-5-5"; // snabb och billig
    private static final int MAX_HISTORY = 20;

    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper mapper = new ObjectMapper();
    private final List<Message> history = new ArrayList<>();
    private final String apiKey;
    private final String apiUrl;
    private final String systemPrompt;

    public Chatbot(String apiKey, String apiUrl, String systemPrompt) {
        this.apiKey = apiKey;
        this.apiUrl = apiUrl;
        this.systemPrompt = systemPrompt;
    }

    public String send(String userText) throws IOException, InterruptedException {
        history.add(new Message("user", userText));

        ObjectNode body = mapper.createObjectNode();
        body.put("model", MODEL);
        body.put("max_tokens", 1024);
        body.put("system", systemPrompt);
        ArrayNode messages = body.putArray("messages");
        for (Message m : history) {
            messages.addObject().put("role", m.role()).put("content", m.content());
        }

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

        String answer = mapper.readTree(response.body()).path("content").path(0).path("text").asText("");
        history.add(new Message("assistant", answer));
        trimHistory();
        return answer;
    }

    // Behåll bara de senaste meddelandena, annars kostar samtalet allt mer
    private void trimHistory() {
        while (history.size() > MAX_HISTORY) {
            history.remove(0);
        }
    }

    public int historySize() {
        return history.size();
    }
}
```

## Köra den i en loop

```java
public class Main {
    public static void main(String[] args) throws Exception {
        String apiKey = System.getenv("ANTHROPIC_API_KEY");
        if (apiKey == null) {
            throw new IllegalStateException("ANTHROPIC_API_KEY saknas");
        }

        Chatbot bot = new Chatbot(apiKey, "https://api.anthropic.com/v1/messages",
                "Du är en vänlig Java-tutor. Svara alltid på svenska.");

        Scanner scanner = new Scanner(System.in);
        System.out.println("Chatbot startad. Skriv 'sluta' för att avsluta.\n");

        while (true) {
            System.out.print("Du: ");
            String input = scanner.nextLine();
            if (input.equalsIgnoreCase("sluta")) {
                break;
            }
            System.out.println("AI: " + bot.send(input));
            System.out.println();
        }
    }
}
```

## Exempel på körning

Två meddelanden mot testservern:

```
Hej Anna! Vad kan jag hjälpa dig med?
Du heter Anna.
Historik: 4 meddelanden
```

## Viktiga detaljer

- `history` byggs upp för varje meddelande
- Hela historiken skickas med varje API-anrop, vilket kostar tokens
- Rensa historiken (eller skapa ett nytt objekt) för en ny konversation
- Claude Haiku är bra för chatbotar: snabb och billig

La du märke till att det inte finns något magiskt minne? Vi skickar om allt, varje gång. Som att återberätta hela filmen före varje ny replik.

## Tokenhantering

Om konversationen blir lång börjar det kosta. Enkel strategi: behåll bara de senaste N meddelandena. Det är vad `trimHistory()` gör i klassen ovan (`MAX_HISTORY = 20`).
