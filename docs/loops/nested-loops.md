---
title: Nästlade loopar
author: Marcus Ackre Medina
description: "En loop inuti en annan loop: den yttre styr hur många gånger den inre körs helt och hållet, om och om igen."
parent: Loopar
nav_order: 60
---
# Nästlade loopar

## Introduktion

Nästlade loopar är en viktig koncept inom programmering som involverar att ha en loop inuti en annan loop. Detta möjliggör upprepning av en uppsättning instruktioner i flera dimensioner.

## Vad är nästlade loopar?

Nästlade loopar kan beskrivas som loopar som existerar inuti en annan loop. Den inre loopen upprepas lika många gånger som den yttre loopen bestämmer. Ett vanligt exempel är att upprepa en sekvens av tecken flera gånger. Till exempel, om vi vill säga "A B C" tre gånger, skulle resultatet bli "ABC ABC ABC" med hjälp av nästlade loopar.

I kodexemplet nedan använder vi Java för att upprepa tecknen i en array och separera varje uppsättning med ett mellanslag:

```java
char[] letters = {'A', 'B', 'C'};

for(int i = 0; i < 3; i++) {
    for(char letter : letters) {
        System.out.print(letter);
    }
    System.out.print(' ');
}
```

Resultatet blir:

```text
ABC ABC ABC
```

## Ett enkelt exempel — multiplikationstabellen

```java
for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 3; col++) {
        System.out.print(row * col + "\t");
    }
    System.out.println();
}
```

```text
1	2	3
2	4	6
3	6	9
```

Den yttre loopen (`row`) går tre varv. För **varje** varv av `row` kör den inre loopen (`col`) sina tre varv helt och hållet, innan den yttre loopen går vidare till nästa rad. Totalt antal varv i den inre koden: 3 × 3 = 9, inte 3 + 3.

## Bygga ett mönster

Nästlade loopar är också hur du bygger visuella mönster rad för rad, där varje rad beror på var i loopen du är:

```java
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print(j + " ");
    }
    System.out.println();
}
```

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

Lägg märke till att den inre loopens gräns (`j <= i`) beror på den yttre loopens **aktuella** värde. Det är just det som gör att varje rad blir en siffra längre än den förra.

## Användningsområden

Nästlade loopar används i olika sammanhang där vi behöver upprepa en uppsättning instruktioner i flera dimensioner. Ett vanligt exempel är att bearbeta en matris. Vi kan använda en yttre loop för att representera rader och en inre loop för att representera kolumner och därmed utföra operationer på varje element i matrisen.

Det är mekaniken bakom att loopa igenom en [tvådimensionell array](../data-structures/two-dimensional-arrays.md). Här är ett exempel på en nästlad loop som bearbetar en matris:

```java
for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 3; col++) {
        System.out.println("Row: " + row + ", Column: " + col);
    }
}
```

Resultatet blir:

```text
Row: 1, Column: 1
Row: 1, Column: 2
Row: 1, Column: 3
Row: 2, Column: 1
Row: 2, Column: 2
Row: 2, Column: 3
Row: 3, Column: 1
Row: 3, Column: 2
Row: 3, Column: 3
```

Tänk på en klocka: minutvisaren går ett helt varv för varje steg timvisaren tar. Den inre loopen är minutvisaren.

## Prestanda — tänk på antalet varv

Två nästlade loopar med `n` varv var ger `n²` totala varv genom den inre koden, inte `2n`. Tre nästlade loopar ger `n³`. Det växer snabbt:

| Nästling | `n = 10` | `n = 100` | `n = 1000` |
|---|---|---|---|
| En loop | 10 | 100 | 1 000 |
| Två nästlade | 100 | 10 000 | 1 000 000 |
| Tre nästlade | 1 000 | 1 000 000 | 1 000 000 000 |

För små `n` spelar det sällan roll. Loopar du igenom en stor datamängd i flera nästlade varv är det värt att fråga dig om det verkligen behöver vara `n²`. Ofta finns en smartare lösning, till exempel ett [HashSet](../data-structures/hash-set.md) eller en [Map](../data-structures/map.md) som gör uppslagningen till `O(1)` i stället för att loopa igenom allt igen för varje element.

## Fördelar

Nästlade loopar är kraftfulla verktyg som hjälper oss att automatisera upprepningsuppgifter och bearbeta data i flera dimensioner. Genom att använda nästlade loopar kan vi skapa mer effektiv och strukturerad kod.

## Begränsningar

Det är viktigt att vara medveten om prestanda när vi använder nästlade loopar. Antalet iterationer kan snabbt öka och leda till längre exekveringstider om de inte används effektivt. Det är viktigt att överväga alternativa lösningar eller optimeringar om det finns möjlighet att förbättra prestandan.

## Exempelkod - Nästlade loopar i en matris

Här är ett exempel på hur nästlade loopar kan användas för att bearbeta en matris i Java:

```java
// Skapa en 3x3 matris
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Använd nästlade loopar för att bearbeta varje element i matrisen
for (int row = 0; row < 3; row++) {
    for (int col = 0; col < 3; col++) {
        System.out.println("Element på rad " + (row + 1) + ", kolumn " + (col + 1) + ": " + matrix[row][col]);
    }
}
```

Resultatet blir:

```text
Element på rad 1, kolumn 1: 1
Element på rad 1, kolumn 2: 2
Element på rad 1, kolumn 3: 3
Element på rad 2, kolumn 1: 4
Element på rad 2, kolumn 2: 5
Element på rad 2, kolumn 3: 6
Element på rad 3, kolumn 1: 7
Element på rad 3, kolumn 2: 8
Element på rad 3, kolumn 3: 9
```

## Termer

Här finns en lista på termer som används i artikeln:

| Term            | Förklaring                                                           |
| --------------- | -------------------------------------------------------------------- |
| Nästlade loopar | Loopar som finns inuti en annan loop.                                |
| Yttre loop      | Den överordnade loopen som innehåller den inre loopen.               |
| Inre loop       | Den loop som finns inuti den yttre loopen och upprepas flera gånger. |

## Slutsats

Nästlade loopar är ett viktigt koncept inom programmering som möjliggör upprepningsuppgifter i flera dimensioner. Genom att använda nästlade loopar kan vi effektivt bearbeta data och skapa strukturerad kod för olika användningsområden. Det är viktigt att vara medveten om prestanda och optimering när vi använder nästlade loopar för att undvika onödig komplexitet och långa exekveringstider. Med rätt användning kan nästlade loopar vara kraftfulla verktyg för att hantera komplexa uppgifter inom programmering.

## TL;DR

Nästlade loopar är loopar som finns inuti en annan loop och används för att upprepa instruktioner i flera dimensioner. De är kraftfulla verktyg för att hantera komplexa uppgifter, som bearbetning av matriser. Det är viktigt att vara medveten om prestanda och optimering när vi använder nästlade loopar. Genom att välja rätt typ av loop och använda den på rätt sätt kan vi skapa mer effektiv och strukturerad kod.
