---
title: Namngivna loopar
author: Marcus Ackre Medina
description: "Namngivna loopar med break och continue i Java: hoppa ur eller vidare i en yttre loop."
parent: Loopar
nav_order: 100
---
# Namngivna loopar

När du har nästlade loopar kan `break` och `continue` bara styra den innersta loopen. Med namngivna loopar (*labels*) kan du peka ut exakt vilken loop du vill bryta ur eller hoppa vidare i.

I Java har det funnits sedan version 1.0. (C# får motsvarande först i C# 15, som i skrivande stund är en förhandsversion.)

## När du läst detta ska du kunna

- Namnge en loop med en etikett
- Använda `break etikett` för att hoppa ur en yttre loop
- Använda `continue etikett` för att hoppa till nästa varv i en yttre loop
- Förklara när detta är bättre än en boolean-flagga

## Syntax

Sätt etiketten direkt före loop-nyckelordet, följt av kolon:

```java
outerLoop:
for (int[] row : matrix) {
    for (int item : row) {
        if (item == target)
            break outerLoop;
    }
}
```

## Problemet namngivna loopar löser

Utan etiketter behöver du en flagga för att signalera att den yttre loopen ska avslutas:

```java
// Utan namngivna loopar, krånglig flagga
boolean found = false;

for (int[] row : matrix) {
    for (int item : row) {
        if (item == target) {
            found = true;
            break;
        }
    }

    if (found) break;
}
```

```java
// Med namngivna loopar, direkt och tydligt
outerLoop:
for (int[] row : matrix) {
    for (int item : row) {
        if (item == target)
            break outerLoop;
    }
}
```

## break: hoppa ur en yttre loop

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

int target = 5;
boolean found = false;

searchLoop:
for (int row = 0; row < matrix.length; row++) {
    for (int col = 0; col < matrix[row].length; col++) {
        if (matrix[row][col] == target) {
            System.out.println("Hittade " + target + " på rad " + row + ", kolumn " + col);
            found = true;
            break searchLoop;
        }
    }
}

System.out.println(found ? "Klar." : "Hittades inte.");
```

### Utskrift

```text
Hittade 5 på rad 1, kolumn 1
Klar.
```

## continue: hoppa till nästa varv i yttre loop

`continue` med en etikett hoppar vidare till nästa iteration av den namngivna loopen, och hoppar alltså ur den inre loopen helt:

```java
List<List<String>> departments = List.of(
    List.of("Anna", "SKIP", "Björn"),
    List.of("Clara", "David"),
    List.of("SKIP", "Emma"));

nextDept:
for (List<String> dept : departments) {
    for (String name : dept) {
        if (name.equals("SKIP"))
            continue nextDept;   // Hoppar till nästa avdelning

        System.out.println(name);
    }
}
```

### Utskrift

```text
Anna
Clara
David
```

Varje avdelning som innehåller `"SKIP"` avslutas direkt och nästa startar. (Därför blir det ingen `Björn` och ingen `Emma`.)

## Etikettnamn

Etiketter kan heta vad som helst. Välj något som beskriver vad loopen gör, och skriv dem i camelCase:

```java
rowSearch:
for (int i = 0; i < rows; i++) { ... }

pageLoop:
for (var page : pages) { ... }

retryLoop:
while (attempts < maxAttempts) { ... }
```

Etiketter går även att sätta på ett vanligt block, och `break etikett` hoppar då ut ur det. Det används sällan.

Behöver du tre nivåer loopar och två etiketter? Då kanske det är dags att bryta ut en metod. `return` ur en metod är ofta enklare än någon etikett.

Och nej, det här är inte `goto`. Java reserverar ordet `goto` men använder det inte till något. Etiketter kan bara hoppa *ut* ur eller *vidare* i en loop du redan är inne i.

## TL;DR

| Sats | Vad den gör |
|------|-------------|
| `break label;` | Hoppar ur den namngivna loopen direkt |
| `continue label;` | Hoppar till nästa varv i den namngivna loopen |

Använd namngivna loopar när du annars skulle behöva en boolean-flagga för att kommunicera ut ur en inre loop.
