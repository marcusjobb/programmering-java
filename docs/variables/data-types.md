---
title: Datatyper
author: Marcus Ackre Medina
description: "En datatyp talar om för Java vilken sorts data som ska lagras i en variabel och hur mycket plats det tar."
parent: Variabler
nav_order: 20
---
# Datatyper

En datatyp talar om för Java vad för slags data som ska lagras i en variabel, och hur mycket plats det tar i minnet. Utan det vet kompilatorn ingenting. "En siffra? En text? Ett ja eller nej?" Kompilatorn är noga på den punkten.

## När du läst detta ska du kunna

- Namnge de vanligaste typerna och vad de lagrar
- Välja rätt typ för rätt data
- Förklara varför pengar inte lagras i `double`
- Veta att `String` är en referenstyp

## De vanligaste typerna

Det finns många typer i Java, men i praktiken använder du dessa hela tiden:

| Typ          | Vad den lagrar                | Exempel                      |
| ------------ | ----------------------------- | ---------------------------- |
| `int`        | Heltal                        | `42`, `-7`, `1138`           |
| `double`     | Decimaltal                    | `3.14`, `-0.5`, `9999.99`    |
| `BigDecimal` | Decimaltal (exakt, pengar)    | `new BigDecimal("199.99")`   |
| `String`     | Text                          | `"Hej!"`, `"Obi Wan Kenobi"` |
| `boolean`    | Sant eller falskt             | `true`, `false`              |
| `char`       | Ett enda tecken               | `'A'`, `'!'`, `'9'`          |

`int`, `double`, `boolean` och `char` är **primitiva typer** med gemena namn. `String` och `BigDecimal` är klasser med versal i början. Skillnaden förklaras i [Typer](types.md).

## Så här ser det ut i kod

```java
// Antal poäng i ett spel, heltal
int score = 1138;

// Priset på en kaffekopp, exakt decimaltal
BigDecimal price = new BigDecimal("29.90");

// Spelarens namn
String playerName = "Pelle";

// Är spelaren vid liv?
boolean isAlive = true;

// Första bokstaven i betyget
char grade = 'A';
```

`BigDecimal` kräver `import java.math.BigDecimal;` överst i filen.

## Välj rätt typ

Väljer du fel typ går det ibland att kompilera, men du riskerar konstiga fel.

```java
// Inte bra: du förlorar decimaldelen
int wrongPrice = (int) 29.90;
System.out.println(wrongPrice);   // 29, öresdelen försvann
```

```text
29
```

Java protesterar om du försöker tilldela `int price = 29.90;` rakt av, eftersom information skulle gå förlorad. Casten `(int)` är ditt sätt att säga "jag vet, gör det ändå".

Text och siffror blandas inte heller som man kan tro:

```java
String count = "5";
System.out.println(count + 3);   // 53, text plus siffra blir mer text

int c = 5;
System.out.println(c + 3);       // 8
```

```text
53
8
```

Tänk att datatypen är lådans form. Text passar inte i en låda för heltal, hur hårt du än trycker.

## double eller BigDecimal?

Båda lagrar decimaltal, men de är inte samma sak.

- `double` är snabb och tar lite minne. Används för matte, fysik och koordinater.
- `BigDecimal` är exakt men tyngre. Används när varje öre räknas: priser, skatter, finans.

```java
double pi = 3.14159;                          // Tillräckligt exakt för koordinater
BigDecimal price = new BigDecimal("149.95");   // Exakt, inget avrundningsfel
```

Skriv priset som en **sträng** när du skapar ett `BigDecimal`. `new BigDecimal(149.95)` skulle ta det redan felaktiga `double`-värdet med sig. Mer om det i [Decimaltal](decimals.md) och [decimal och BigDecimal](decimal.md).

## String är speciell

`String` är en referenstyp, inte en primitiv typ som `int` och `boolean`. Det märks bland annat på att du anropar metoder på den:

```java
String city = "Göteborg";
int length = city.length();         // 8
String upper = city.toUpperCase();  // "GÖTEBORG"
```

```text
8 GÖTEBORG
```

---
Sådärja. Nu vet du vad du stoppar in i variablerna. Nästa steg: testa med fel typ och se vad kompilatorn säger. Det lär man sig bra av.
