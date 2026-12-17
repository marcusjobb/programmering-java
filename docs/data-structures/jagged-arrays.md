---
title: Jagged arrays
description: "En tvådimensionell array i Java är egentligen en array av arrayer, och då behöver inte raderna vara lika långa. En taggig array är rätt när radlängden varierar."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 60
---
# Jagged arrays

En [tvådimensionell array](two-dimensional-arrays.md) ser ut som ett rutnät där alla rader är lika långa. Men ibland varierar radlängden: en triangel av tal, en lista med olika antal elever per klass eller ett schema där olika dagar har olika antal pass. Då är en jagged array ("taggig array") rätt verktyg: en array där varje rad är sin egen, självständiga array, med sin egen längd.

## När du läst detta ska du kunna

- Förklara skillnaden mellan en jagged array och en rektangulär tvådimensionell array
- Skapa en jagged array med rader av olika längd
- Loopa igenom en jagged array

## Skillnaden mot en riktig matris

I Java finns det bara en sorts tvådimensionell array: **en array av arrayer**. Den yttre arrayen håller referenser till andra, helt separata arrayer, och de behöver inte vara lika långa. Skriver du `new int[3][5]` skapar Java bara de tre raderna åt dig, alla fem platser långa. En jagged array är samma sak, där du själv bestämmer radlängderna. Namnet "jagged" (taggig) syftar på att raderna, om du ritar upp dem, inte bildar en jämn rektangel utan en taggig kant.

(Den som kommer från C# kan notera att Java inte har någon separat `[,]`-typ. Det som kallas `int[][]` här är det som C# kallar jagged array.)

## Skapa en jagged array

```java
int[][] triangel = new int[4][];

triangel[0] = new int[] { 1 };
triangel[1] = new int[] { 1, 2 };
triangel[2] = new int[] { 1, 2, 3 };
triangel[3] = new int[] { 1, 2, 3, 4 };
```

`new int[4][]` skapar bara den yttre arrayen: fyra platser som var och en ska innehålla en egen `int[]`. Tills du fyller dem är de `null`, och försöker du läsa `triangel[0][0]` för tidigt får du en `NullPointerException`. Lägg märke till att de fyra raderna sätts separat, och att var och en får precis så många element som den behöver.

Du kan också byta ut en rad i efterhand, även i en "vanlig" matris:

```java
int[][] ruta = new int[2][3];
ruta[1] = new int[5];
System.out.println(Arrays.deepToString(ruta));   // [[0, 0, 0], [0, 0, 0, 0, 0]]
```

## Loopa igenom en jagged array

```java
for (int rad = 0; rad < triangel.length; rad++) {
    for (int kolumn = 0; kolumn < triangel[rad].length; kolumn++) {
        System.out.print(triangel[rad][kolumn] + " ");
    }
    System.out.println();
}
```

Utskrift:

```text
1 
1 2 
1 2 3 
1 2 3 4 
```

Lägg märke till att den inre loopens gräns är `triangel[rad].length`, inte ett fast tal: varje rad frågas om sin **egen** längd, eftersom den kan skilja sig från de andra. Använd alltid den vanan, även för rektangulära matriser. Då fungerar koden oavsett hur matrisen skapats.

## När väljer man vilken?

Om alla rader **ska** vara lika långa (ett rutnät, ett schackbräde, en bild) skapar du den med `new int[rader][kolumner]` och litar på att alla rader är lika långa. Den är enklare att skapa, och du slipper buggar där någon råkat byta ut en rad mot en annan längd. Skapa en jagged array bara när radlängden faktiskt **ska** variera som en del av datan du representerar. Behöver du dessutom lägga till rader efteråt är en `List<int[]>` eller `List<List<Integer>>` oftast bättre, se [List](list.md).

Tänk bokhylla där varje hyllplan får vara olika långt. Snyggt? Nej. Praktiskt? Ibland.

## TL;DR

| Vad | Syntax |
|-----|--------|
| Skapa yttre array | `int[][] triangel = new int[4][];` |
| Skapa en rad | `triangel[0] = new int[] { 1, 2, 3 };` |
| Läsa en cell | `triangel[rad][kolumn]` |
| Radens längd | `triangel[rad].length` (olika per rad) |
| Passar när | Raderna har olika, meningsfullt olika längd |
