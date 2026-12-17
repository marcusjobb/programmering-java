---
title: Switch
author: Marcus Ackre Medina
description: "Jämför ett värde mot många alternativ med switch: klassisk syntax, pilsyntax och switch-uttryck."
parent: If
nav_order: 20
---
# Switch

Ibland behöver du jämföra ett och samma värde mot många möjliga alternativ. Du kan göra det med en lång kedja av `if / else if / else`, men efter tre–fyra grenar börjar det bli svårläst. Då är `switch` ett tydligare alternativ.

`switch` tar ett värde, jämför det mot en lista av `case`-etiketter och hoppar direkt till det som matchar.

## När du läst detta ska du kunna

- Skriva en klassisk `switch`-sats med `case`, `break` och `default`
- Förklara fall-through och varför `break` behövs
- Använda pilsyntax (`->`) och switch-uttryck med `yield`
- Välja mellan `switch` och `if/else`

## Switch-sats: klassisk syntax

```java
int grade = 4;

switch (grade) {
    case 5:
        System.out.println("Utmärkt!");
        break;
    case 4:
        System.out.println("Bra jobbat!");
        break;
    case 3:
        System.out.println("Godkänt.");
        break;
    case 1:
    case 2:
        System.out.println("Ej godkänt.");
        break;
    default:
        System.out.println("Ogiltigt betyg.");
}
```

```text
Bra jobbat!
```

- `case` matchar ett specifikt värde
- `break` avslutar det aktuella fallet
- `default` körs om inget `case` matchade, som `else` i en if-kedja

`case 1:` och `case 2:` staplade utan `break` emellan är ett avsiktligt fall-through: båda leder till samma utskrift.

## Fallgrop: glömt break

Det här skiljer Java från C#. I Java är fall-through **tillåtet**, och kompilatorn varnar inte. Glömmer du `break` fortsätter körningen rakt ner i nästa `case`:

```java
switch (5) {
    case 5:
        System.out.println("Utmärkt!");
        // saknas break, faller igenom till case 4!
    case 4:
        System.out.println("Bra jobbat!");
        break;
}
```

```text
Utmärkt!
Bra jobbat!
```

Det är en av Javas klassiska buggkällor. Den moderna pilsyntaxen nedan har inget fall-through alls, så föredra den.

## Pilsyntax: ingen break, flera värden

Sedan Java 14 kan du skriva `case ... ->`. Då körs bara den högra sidan, och inget faller igenom. Flera värden skiljs med komma:

```java
String day = "Lördag";

switch (day) {
    case "Måndag", "Tisdag", "Onsdag", "Torsdag", "Fredag" -> System.out.println("Det är en vardag.");
    default -> System.out.println("Det är helg!");
}
```

```text
Det är helg!
```

Om `day` innehåller ett oväntat värde fångas det av `default` i stället för att tyst ignoreras.

```mermaid
flowchart TD
    A[Starta med betyg] --> B{grade == 5?}
    B -->|Ja| C[Utmärkt!]
    B -->|Nej| D{grade == 4?}
    D -->|Ja| E[Bra jobbat!]
    D -->|Nej| F{grade == 3?}
    F -->|Ja| G[Godkänt.]
    F -->|Nej| H{grade == 1 eller 2?}
    H -->|Ja| I[Ej godkänt.]
    H -->|Nej| J[default: Ogiltigt betyg.]
    C & E & G & I & J --> K[Slut]
```

## Switch-uttryck

Ett switch-uttryck returnerar ett värde direkt. Jämför gammalt och nytt:

```java
// Klassisk switch
String dayName;
switch (dayNumber) {
    case 1: dayName = "Måndag"; break;
    case 2: dayName = "Tisdag"; break;
    default: dayName = "Okänd"; break;
}

// Switch-uttryck
String dayName = switch (dayNumber) {
    case 1 -> "Måndag";
    case 2 -> "Tisdag";
    case 3 -> "Onsdag";
    case 4 -> "Torsdag";
    case 5 -> "Fredag";
    default -> "Helg eller okänd";
};

System.out.println(dayName);   // med dayNumber = 3: Onsdag
```

Observera semikolonet efter den sista `}`: det är en tilldelning. Ett switch-uttryck **måste** täcka alla fall, så `default` behövs (eller att alla värden i en `enum` finns med).

Behöver en gren flera satser används ett block och `yield` för att leverera värdet:

```java
int letters = switch (day) {
    case "Lördag" -> {
        System.out.println("Räknar bokstäver...");
        yield day.length();
    }
    default -> 0;
};
```

```text
Räknar bokstäver...
```

(`letters` blir `6`.) Switch-uttryck passar bäst när du omvandlar ett värde till ett annat.

## Switch med String och enum

`switch` fungerar på `int`, `char`, `String`, `enum` och några fler typer (men inte `long`, `double` eller `boolean`).

```java
String color = "röd";

String hex = switch (color) {
    case "röd" -> "#FF0000";
    case "grön" -> "#00FF00";
    case "blå" -> "#0000FF";
    default -> "#000000";
};

System.out.println(hex);   // #FF0000
```

Med en `enum` slipper du `default`, om alla värden finns med. Kompilatorn kontrollerar åt dig, och lägger du till en ny dag i enumen får du kompileringsfel på alla switchar som glömt den:

```java
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY }

boolean weekend = switch (day) {
    case SATURDAY, SUNDAY -> true;
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> false;
};
```

Se även [Enum](../variables/enum.md). Switch kan göra mer än att jämföra värden, till exempel kontrollera typen på ett objekt. Det finns på [Mönstermatchning](pattern-matching.md).

## Switch eller if/else, när väljer du vad?

| Situation | Använd |
|-----------|--------|
| Samma variabel mot fasta värden | `switch` |
| Villkor med intervall (`>`, `<`, `>=`) | `if / else if` |
| Kombinerade villkor (`&&`, `\|\|`) | `if / else if` |
| Mer än fyra–fem fasta alternativ | `switch` (lättare att läsa) |
| Tilldela ett värde baserat på ett uttryck | Switch-uttryck |

Glöm inte `default`. Verkligheten hittar alltid ett fall du inte tänkt på.

## TL;DR

`switch` matchar ett värde mot flera `case`. Använd pilsyntaxen (`case X ->`) i nya program: ingen `break`, inget fall-through, flera värden med komma. I klassisk syntax faller körningen igenom om du glömmer `break`. Switch-uttryck returnerar ett värde direkt, med `yield` i block. Se även [lathunden](../lathund/switch.md).
