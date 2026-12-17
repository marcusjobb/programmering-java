---
title: Decision helper
description: "En applikation som samlar in flera inputs från användaren, ber AI analysera dem och presenterar en strukturerad rekommendation."
parent: AI-exempel
nav_order: 30
---
# Decision helper: AI som beslutsrådgivare

En applikation som samlar in flera inputs från användaren, ber AI analysera dem och presenterar en strukturerad rekommendation. Visar hur du kan styra AI:t att returnera strukturerade data.

## Idén

```
Input 1: "Vi överväger att byta databas från MSSQL till PostgreSQL"
Input 2: "Teamet har 5 år MSSQL-erfarenhet, 0 år PostgreSQL"
Input 3: "Systemet hanterar 10 000 transaktioner/dag"
Input 4: "Budget: begränsad, 2 månader för migrering"
↓
AI analyserar alla inputs
↓
Strukturerat svar: bedömning, risker, fördelar, rekommendation, nästa steg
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
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Collectors;

public class DecisionHelper {
    // Modell för det strukturerade svaret
    public record DecisionAssessment(
            String assessment,
            List<String> risks,
            List<String> advantages,
            String recommendation,
            List<String> nextSteps) {}

    private static final String MODEL = "claude-sonnet-5-5";
    private static final String SYSTEM_PROMPT = """
            Du är en erfaren IT-arkitekt och beslutsrådgivare.
            Analysera givna faktorer och svara ALLTID med JSON i exakt detta format:
            {
              "assessment": "Positiv" | "Neutral" | "Negativ",
              "risks": ["risk 1", "risk 2"],
              "advantages": ["fördel 1", "fördel 2"],
              "recommendation": "En mening med din rekommendation",
              "nextSteps": ["steg 1", "steg 2", "steg 3"]
            }
            Svara BARA med JSON, inga förklaringar utanför.
            """;

    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper mapper = new ObjectMapper();
    private final String apiKey;
    private final String apiUrl;

    public DecisionHelper(String apiKey, String apiUrl) {
        this.apiKey = apiKey;
        this.apiUrl = apiUrl;
    }

    public DecisionAssessment analyze(String question, List<String> factors)
            throws IOException, InterruptedException {
        String factorText = IntStream.range(0, factors.size())
                .mapToObj(i -> "- Faktor " + (i + 1) + ": " + factors.get(i))
                .collect(Collectors.joining("\n"));

        String prompt = """
                Beslutsfråga: %s

                Faktorer att väga in:
                %s

                Analysera och ge din rekommendation som JSON.
                """.formatted(question, factorText);

        ObjectNode body = mapper.createObjectNode();
        body.put("model", MODEL);
        body.put("max_tokens", 1024);
        body.put("system", SYSTEM_PROMPT);
        body.putArray("messages").addObject().put("role", "user").put("content", prompt);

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
        String text = mapper.readTree(response.body()).path("content").path(0).path("text").asText("{}");
        return mapper.readValue(text, DecisionAssessment.class);
    }
}
```

`DecisionAssessment` är en `record`, och Jackson kan läsa JSON rakt in i den. Fältnamnen i systemprompten (`assessment`, `risks` och så vidare) måste vara samma som komponenterna i recorden.

## Presentera resultatet

```java
DecisionAssessment a = helper.analyze(question, factors);

System.out.println("BEDÖMNING: " + a.assessment());
System.out.println("\nREKOMMENDATION:\n  " + a.recommendation());

System.out.println("\nRISKER:");
a.risks().forEach(r -> System.out.println("  ⚠ " + r));

System.out.println("\nFÖRDELAR:");
a.advantages().forEach(f -> System.out.println("  ✓ " + f));

System.out.println("\nNÄSTA STEG:");
for (int i = 0; i < a.nextSteps().size(); i++) {
    System.out.println("  " + (i + 1) + ". " + a.nextSteps().get(i));
}
```

## Exempel på körning

Mot testservern med två faktorer:

```
DecisionAssessment[assessment=Neutral, risks=[Kunskapsglapp], advantages=[Lägre kostnad], recommendation=Pilot först, nextSteps=[Pilot, Utbilda]]
```

## Designprinciper i exemplet

- **System prompt styr formatet:** AI:t returnerar JSON i ett exakt format
- **Record för deserialisering:** starkt typat svar
- **Felhantering:** en modell kan svara med något annat än JSON. Då kastar `readValue` ett `JsonProcessingException`, och det bör du fånga i din egen kod
