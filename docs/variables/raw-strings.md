---
title: Raw strings och textblock
author: Marcus Ackre Medina
description: "Textblock, \"\"\"...\"\"\", gör flerradiga strängar med JSON, HTML och SQL läsbara utan escape-tecken (Java 15)."
parent: Variabler
nav_order: 270
---
# Raw strings och textblock

Tre citattecken (`"""`) öppnar ett **textblock**: en sträng som kan sträcka sig över flera rader och innehålla citattecken utan escape-tecken. Perfekt för JSON, HTML och SQL som annars kräver en djungel av `\"` och `\n`.

Java har inte "raw strings" i C#:s mening, där *ingenting* tolkas. I ett textblock fungerar `\n`, `\t` och `\\` fortfarande. Det är ett textblock, inte en rå sträng. Textblock kom som standard i Java 15.

## När du läst detta ska du kunna

- Skriva textblock med `"""`
- Bädda in JSON, HTML och SQL utan att escapa citattecken
- Förstå hur indragningen bestäms
- Sätta in värden med `formatted`
- Kontrollera radbrytningar med `\` och `\s`

## Problemet textblock löser

```java
// Gammal stil, svår att läsa
String old = "{\n  \"name\": \"Anna\",\n  \"age\": 30\n}\n";
```

```java
// Textblock, exakt som du ser det
String json = """
        {
          "name": "Anna",
          "age": 30
        }
        """;
```

Båda strängarna är identiska. Kolla själv: `json.equals(old)` ger `true`.

## Grundregler

```java
String text = """
    Hej, världen!
    Det här är ett textblock.
    Inga escape-tecken behövs.
    """;
```

- Den öppnande `"""` måste följas av en radbrytning. Texten börjar på raden efter.
- Raden med den stängande `"""` räknas med: står den på en egen rad slutar texten med en radbrytning.

### Indragning

Java tar bort den indragning som är gemensam för alla rader. Den minsta indragningen räknas ut från raderna med text **och** raden med den stängande `"""`. Det som är mer indraget än så blir kvar:

```java
String indent = """
        Rad 1
        Rad 2
    """;
```

Den stängande `"""` står 4 blanksteg in, texten 8. Resultatet innehåller alltså 4 blanksteg framför varje rad (här utskrivet med `·` för mellanslag):

```text
····Rad·1
····Rad·2
```

Flytta den stängande `"""` längre in och mer klipps bort. Vill du inte ha någon radbrytning sist, sätt `"""` direkt efter sista texten:

```java
String noNewline = """
    Rad 1
    Rad 2""";   // slutar på "2", ingen radbrytning
```

## JSON utan escape-tecken

```java
String json = """
        {
          "user": {
            "id": 42,
            "name": "Marcus",
            "roles": ["admin", "teacher"]
          }
        }
        """;
```

## SQL

```java
String sql = """
        SELECT u.name, COUNT(o.id) AS order_count
        FROM users u
        LEFT JOIN orders o ON o.user_id = u.id
        WHERE u.is_active = 1
        GROUP BY u.name
        ORDER BY order_count DESC
        """;
```

## Sätta in värden: formatted

Java har ingen stränginterpolering som C#:s `$"..."`. Använd `formatted` (samma koder som [String.format](string-format.md)):

```java
String name = "Anna";
int age = 30;

String json = """
        {
          "name": "%s",
          "age": %d
        }
        """.formatted(name, age);

System.out.print(json);
```

```text
{
  "name": "Anna",
  "age": 30
}
```

Ska ett procenttecken stå kvar skriver du `%%`:

```java
String template = """
        Hej %s!
        Procent: 100%%
        """.formatted(name);
```

```text
Hej Anna!
Procent: 100%
```

Du kanske hört talas om *string templates* som skulle ge riktig interpolering. De fanns som förhandsfunktion i Java 21 och 22 men drogs tillbaka i Java 23. Använd `formatted`.

## Radbrytningar och mellanslag

Två specialtecken är till för textblock:

```java
String longLine = """
        Det här är en lång rad som \
        fortsätter på nästa rad.
        """;
```

`\` sist på en rad tar bort radbrytningen, så båda raderna blir en. Utskriften:

```text
Det här är en lång rad som fortsätter på nästa rad.
```

Mellanslag sist på en rad tas bort automatiskt. Vill du behålla dem, skriv `\s` (som är ett mellanslag):

```java
String space = """
        Rad med mellanslag sist:\s\s
        Klart""";
```

## Citattecken i textblock

Ett eller två citattecken i rad går bra. Tre i rad avslutar blocket, så ett av dem escapas:

```java
String quotes = """
        Det här innehåller \""" tre citattecken.
        Och "ett" eller ""två"" går bra.
        """;
```

```text
Det här innehåller """ tre citattecken.
Och "ett" eller ""två"" går bra.
```

## Blandat med regex

Bakåtstreck tolkas fortfarande, så ett regex i ett textblock behöver ändå `\\d`. Se [Regex](regex.md).

Alla som har räknat bakstreck i en JSON-sträng förtjänar det här.

## TL;DR

```java
String json = """
        {
          "name": "Marcus",
          "active": true
        }
        """;

String greeting = """
        Hej, %s!
        """.formatted(name);
```

Textblock gör JSON, HTML och SQL läsliga. Tre citattecken, radbrytning efter de första, och du slipper nästan all escaping. Indragningen styrs av den stängande `"""`.
