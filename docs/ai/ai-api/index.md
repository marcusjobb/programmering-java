---
title: AI-API
description: "Du kan anropa AI-modeller direkt från din Java-applikation via HTTP. Det är samma mönster som alla andra REST-API:er."
parent: AI
nav_order: 40
has_children: true
---
# AI-API

Du kan anropa AI-modeller direkt från din Java-applikation via HTTP. Det är samma mönster som alla andra REST-API:er: en POST-förfrågan med JSON-body, ett JSON-svar tillbaka.

## Vad du behöver

1. En API-nyckel från respektive leverantör
2. `java.net.http.HttpClient` (inbyggd sedan Java 11, inget beroende behövs)
3. Jackson (`jackson-databind`) för att bygga och läsa JSON

## Leverantörer i detta avsnitt

| Leverantör | Modell | Sida |
|------------|--------|------|
| Anthropic | Claude | [Anthropic API](anthropic.md) |
| OpenAI | GPT-4, GPT-4o | [OpenAI API](openai.md) |

## Säkerhet: aldrig hårdkoda API-nycklar

```java
// Fel: nyckeln syns i koden och i git-historiken
String apiKey = "sk-ant-api03-...";

// Rätt: läs från miljövariabel
String apiKey = System.getenv("ANTHROPIC_API_KEY");
if (apiKey == null) {
    throw new IllegalStateException("ANTHROPIC_API_KEY saknas");
}
```

Lägg nyckeln i en miljövariabel under utveckling, och i hemlighetshanteringen hos din driftmiljö i produktion. Lägg aldrig en `.env` i git.

En läckt nyckel på GitHub är en inbjudan att shoppa på ditt kort. Oh noes! Håll den utanför koden, så slipper vi lösa det sen.
