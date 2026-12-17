---
title: Gemini
description: "Gemini är Googles AI-modell. Den är integrerad i Google Workspace och finns tillgänglig via API. Multimodal från grunden."
parent: AI-modeller
nav_order: 40
---
# Gemini

Gemini är Googles AI-modell. Den är integrerad i Google Workspace (Docs, Gmail, Sheets) och finns tillgänglig via API. Multimodal från grunden: ser text, bild, ljud och video.

> **Smeknamnet "Antigravity"** kommer från `import antigravity` i Python, som ger dig superkrafter. Gemini är Googles svar på att ge AI superkrafter via hela Googles ekosystem.

## Versioner

| Modell | Styrka |
|--------|--------|
| Gemini Ultra | Mest kapabel |
| Gemini Pro | Balanserad, gratis via API |
| Gemini Nano | Kör lokalt på enheten |

## Komma igång

- **Webb:** gemini.google.com
- **API:** ai.google.dev, generöst gratis tier
- **Google AI Studio:** Experimentera med prompts i webbläsaren

## Styrkor för programmerare

- Gratis API med hög gräns: bra för experiment
- Djup Google-integration: Docs, Sheets, Drive
- Bra på multimodala uppgifter (bild → kod)
- Google Search-integration: kan slå upp aktuell information

## API: snabbstart

```java
// Googles Gemini API med java.net.http.HttpClient
String url = "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent";
String apiKey = System.getenv("GOOGLE_API_KEY");

String body = """
        {
          "contents": [
            { "parts": [ { "text": "Förklara dependency injection i Java" } ] }
          ]
        }
        """;
```

Resten, alltså bygga `HttpRequest`, skicka och läsa JSON-svaret, är exakt samma mönster som i [Anthropic API](../ai-api/anthropic.md).

## Prissättning

Gemini Pro är gratis upp till en viss volym per dag. Kontrollera ai.google.dev/pricing.
