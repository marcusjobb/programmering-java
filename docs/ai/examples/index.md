---
title: AI-exempel
description: "Tre konkreta applikationer som visar hur du integrerar AI i Java-program. Alla bygger på samma mönster, HttpClient + JSON, men löser olika problem."
parent: AI
nav_order: 50
has_children: true
---
# AI-exempel

Tre konkreta applikationer som visar hur du integrerar AI i Java-program. Alla bygger på samma mönster, `HttpClient` + JSON, men löser olika problem.

## Vad ingår

| Exempel | Vad det gör |
|---------|-------------|
| [Chatbot](chatbot.md) | En konversation i konsolen, skickar historik med varje anrop |
| [Coder](coder.md) | Skickar in en uppgiftsbeskrivning, får tillbaka Java-kod |
| [Decision helper](decision.md) | Tar emot flera inputs, ber AI analysera och presenterar rekommendation |

## Mönstret som upprepas

```java
// 1. Bygg request-objektet med systemPrompt + användarens meddelande
// 2. Serialisera till JSON
// 3. POST till AI-API:et med API-nyckeln i headern
// 4. Läs svaret som JSON
// 5. Visa texten för användaren
```

Alla tre exempel följer detta mönster. Lär dig ett, förstår du alla.

## Om körningarna

Utskrifterna på sidorna kommer från en körning mot en lokal testserver som svarar i API:ets format, så att koden kan köras utan nyckel. Ett riktigt språkmodellssvar ser annorlunda ut och varierar från gång till gång.
