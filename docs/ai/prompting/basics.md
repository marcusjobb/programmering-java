---
title: Promptens grunder
description: "En välskriven prompt är skillnaden mellan ett vagt svar och ett svar du kan använda direkt."
parent: Prompting
nav_order: 10
---
# Promptens grunder

En välskriven prompt är skillnaden mellan ett vagt svar och ett svar du kan använda direkt. Det finns ett tydligt mönster som fungerar konsekvent.

## Anatomin av en bra prompt

```
[Roll] Du är en erfaren Java-arkitekt.
[Kontext] Vi bygger ett REST API med Java 21, Maven och Clean Architecture.
[Uppgift] Skapa ett generiskt Repository<T>-interface med en implementation.
[Krav] Inkludera: findById, findAll, save, delete. Inga externa bibliotek.
[Format] Svara med komplett Java-kod och en kort förklaring av designvalet.
```

Varje del är valfri, men ju mer kontext du ger, desto bättre svar.

## Roll: vem är AI:t?

Ge AI en roll som matchar uppgiften:

```
"Du är en senior Java-utvecklare som specialiserar sig på prestandaoptimering."
"Du är en teknisk lärare som förklarar för nybörjare, steg för steg."
"Du är en code reviewer: hitta problem i koden nedan."
```

## Kontext: vad vet AI:t redan?

```
"Vi använder Java 21, JDBC (inte JPA) och PostgreSQL."
"Koden ska fungera som en AWS Lambda (serverless)."
"Vi har redan en abstrakt klass BaseEntity med id, createdAt, updatedAt."
```

## Uppgiften: vad ska göras?

Var specifik. Undvik vaga formuleringar:

| Vag | Specifik |
|-----|----------|
| "Hjälp mig med kod" | "Skriv en metod som validerar ett personnummer (YYYYMMDD-XXXX)" |
| "Gör det bättre" | "Refaktorera denna metod så att den följer SRP" |
| "Förklara detta" | "Förklara varför vi använder CompletableFuture här och vad som händer utan det" |

## Format: hur ska svaret se ut?

```
"Svara bara med kod, inga förklaringar."
"Svara med punktlista, max 5 punkter."
"Börja med TL;DR, sedan detaljer."
"Ge mig tre alternativa lösningar med för- och nackdelar."
```

## Iterera: följdfrågor

En prompt är sällan perfekt. Bygg vidare:

```
"Bra, men gör metoden asynkron."
"Lägg till felhantering för null-input."
"Nu skriv enhetstester för detta."
"Visa samma sak men utan streams."
```

Testa att läsa din prompt som om du vore ny på jobbet. Förstår du vad du ska göra?

## Vanliga misstag

| Misstag | Bättre |
|---------|--------|
| "Skriv ett program" | "Skriv ett konsolprogram som läser en CSV och summerar kolumn 3" |
| "Det funkar inte" | "Jag får NullPointerException på rad 23, här är stacktracen: [...]" |
| "Förklara Java" | "Förklara skillnaden mellan interface och abstrakt klass med kodexempel" |
| Klistra in 500 rader | Klistra in den relevanta metoden + beskriv problemet |

## System prompt: styr AI:ts beteende

I API-anrop (och Claude Code) kan du skicka en system prompt som gäller för hela konversationen:

```java
String systemPrompt = """
        Du är en Java-lärare vid en YH-skola.
        - Förklara alltid på svenska
        - Visa alltid ett kodexempel
        - Rikta dig till studerande med tre månaders erfarenhet
        - Undvik avancerade mönster om de inte är nödvändiga
        """;
```
