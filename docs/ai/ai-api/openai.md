---
title: OpenAI API (ChatGPT)
description: "OpenAIs Chat Completions API är det vanligaste AI-API:et. Det används av ChatGPT, GitHub Copilot och tusentals applikationer."
parent: AI-API
nav_order: 20
---
# OpenAI API: anropa GPT från Java

OpenAIs Chat Completions API är det vanligaste AI-API:et. Det används av ChatGPT, GitHub Copilot och tusentals applikationer.

## Förutsättningar

1. API-nyckel från platform.openai.com
2. Nyckeln i miljövariabel: `OPENAI_API_KEY`
3. Jackson, se [Anthropic API](anthropic.md)

## Grundläggande anrop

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

public class OpenAiClient {
    private static final String MODEL = "gpt-4o";

    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper mapper = new ObjectMapper();
    private final String apiKey;
    private final String apiUrl;

    public OpenAiClient(String apiKey) {
        this(apiKey, "https://api.openai.com/v1/chat/completions");
    }

    public OpenAiClient(String apiKey, String apiUrl) {
        this.apiKey = apiKey;
        this.apiUrl = apiUrl;
    }

    public String ask(String question, String systemPrompt) throws IOException, InterruptedException {
        ObjectNode body = mapper.createObjectNode();
        body.put("model", MODEL);
        body.put("max_tokens", 1024);
        ArrayNode messages = body.putArray("messages");
        if (!systemPrompt.isEmpty()) {
            messages.addObject().put("role", "system").put("content", systemPrompt);
        }
        messages.addObject().put("role", "user").put("content", question);

        HttpRequest request = HttpRequest.newBuilder(URI.create(apiUrl))
                .header("Authorization", "Bearer " + apiKey)
                .header("content-type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(mapper.writeValueAsString(body)))
                .build();

        HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() != 200) {
            throw new IOException("HTTP " + response.statusCode() + ": " + response.body());
        }
        return mapper.readTree(response.body())
                .path("choices").path(0).path("message").path("content").asText("");
    }
}
```

## Använda klienten

```java
String apiKey = System.getenv("OPENAI_API_KEY");
if (apiKey == null) {
    throw new IllegalStateException("OPENAI_API_KEY saknas");
}

OpenAiClient gpt = new OpenAiClient(apiKey);

String answer = gpt.ask(
        "Förklara skillnaden mellan primitiva typer och referenstyper i Java",
        "Du är en Java-lärare. Svara kortfattat på svenska.");

System.out.println(answer);
```

## Skillnader mot Anthropic API

| | OpenAI | Anthropic |
|--|--------|-----------|
| System prompt | Eget `role: "system"`-meddelande | Separat `system`-fält |
| Svar | `choices[0].message.content` | `content[0].text` |
| Auth | `Authorization: Bearer KEY` | `x-api-key: KEY` |
| Version-header | Ej nödvändig | `anthropic-version` krävs |

Logiken är densamma, bara strukturen på JSON skiljer.

## Maven: officiell klient

OpenAI har ett officiellt Java-SDK som förenklar anrop:

```xml
<dependency>
    <groupId>com.openai</groupId>
    <artifactId>openai-java</artifactId>
    <version>5.7.0</version>
</dependency>
```

```java
package ai;

import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.models.ChatModel;
import com.openai.models.chat.completions.ChatCompletion;
import com.openai.models.chat.completions.ChatCompletionCreateParams;

public class OpenAiSdkDemo {
    public static void main(String[] args) {
        // Läser OPENAI_API_KEY ur miljön
        OpenAIClient client = OpenAIOkHttpClient.fromEnv();

        ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
                .model(ChatModel.GPT_4O)
                .addSystemMessage("Du är en Java-lärare. Svara kortfattat på svenska.")
                .addUserMessage("Förklara skillnaden mellan List och Set")
                .build();

        ChatCompletion completion = client.chat().completions().create(params);
        // I version 5.7.0 är fälten i svaret Optional
        completion.choices().orElseThrow().get(0)
                .message().orElseThrow()
                .content().ifPresent(System.out::println);
    }
}
```

Versionsnumret ändras ofta, kolla Maven Central. Notera att i version 5.7.0 är fälten i svaret `Optional`, så koden ovan plockar ut dem med `orElseThrow()`. I andra versioner kan det se annorlunda ut.

Eget `HttpClient`-anrop är bra för att förstå protokollet. I produktion är biblioteket bekvämare.

## Vad som är kontrollerat

`OpenAiClient` är kompilerad och körd mot en lokal testserver. SDK-exemplet kompilerar mot version 5.7.0, men är inte körd eftersom det kräver en riktig nyckel.
