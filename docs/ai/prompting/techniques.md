---
title: Promptingtekniker
description: "Utöver grundstrukturen finns det beprövade tekniker som förbättrar svar dramatiskt."
parent: Prompting
nav_order: 20
---
# Promptingtekniker

Utöver grundstrukturen finns det beprövade tekniker som förbättrar svar dramatiskt.

## Chain-of-thought: tänk högt

Be AI att visa sitt resonemang. Det ger bättre svar och avslöjar om den resonerar fel.

```
"Lös detta steg för steg. Visa ditt resonemang."
"Tänk högt innan du svarar."
"Förklara varför du väljer den här lösningen."
```

Bra för: debuggning, arkitekturbeslut, komplexa algoritmer.

## Few-shot: ge exempel

Visa vad du vill ha genom att ge 1–3 exempel:

```
Gör om de här metoderna till lambdauttryck där det går.

Exempel:
Före:  Comparator<String> c = new Comparator<>() { public int compare(String a, String b) { return a.length() - b.length(); } };
Efter: Comparator<String> c = (a, b) -> a.length() - b.length();

Gör nu samma sak med:
Runnable r = new Runnable() { public void run() { System.out.println("Hej"); } };
```

AI förstår mönstret och upprepar det korrekt.

## Negativa krav: vad du INTE vill ha

```
"Använd INTE streams, bara vanliga loopar."
"Inga externa Maven-beroenden."
"Inga kommentarer i koden."
"Förklara INTE vad koden gör, bara koden."
```

## Persona för code review

```
Du är en sträng code reviewer. Din uppgift är att hitta ALLA problem i koden nedan.
Var direkt, inga artighetsfraser. Prioritera:
1. Säkerhetsproblem
2. Buggar
3. Prestandaproblem
4. Clean Code-brott

Kod:
[klistra in koden]
```

## Konversationsminne: utnyttja kontexten

AI:t minns tidigare meddelanden i samma konversation. Bygg vidare:

```
Konversation:
→ "Skriv en Stack-klass i Java"
← [AI ger koden]
→ "Lägg till en peek-metod"
← [AI uppdaterar klassen]
→ "Skriv enhetstester för alla metoder"
← [AI skriver tester utifrån klassen]
```

Börja om i ny konversation när ämnet byter. Gammal kontext förvirrar.

## Temperatur: kreativitet eller precision

I API-anrop kan du styra kreativiteten med `temperature`:

```java
// temperature: 0.0 = deterministiskt, nästan alltid samma svar (bra för kod)
// temperature: 1.0 = kreativt, mer variation (bra för text)
ObjectNode body = mapper.createObjectNode();
body.put("temperature", 0.2);
```

## Strukturerat output

Be om JSON eller specifikt format för att lättare bearbeta svaret i kod:

```
Svara med JSON i detta format:
{
  "bedömning": "OK" | "Varning" | "Fel",
  "problem": ["problem 1", "problem 2"],
  "förslag": "kort förslag"
}
```

Ett fullständigt exempel som läser svaret till en `record` finns i [Decision helper](../examples/decision.md).

## TL;DR

| Teknik | När |
|--------|-----|
| Chain-of-thought | Komplexa problem, debuggning |
| Few-shot | Formatering, repetitiva transformationer |
| Negativa krav | Undvika bibliotek, stilpreferenser |
| Code review persona | Hitta problem i befintlig kod |
| Strukturerat output | API-svar du ska bearbeta i kod |
