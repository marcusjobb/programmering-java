---
title: Tvådimensionella arrayer
description: "En vanlig array är en rad av platser. Ibland räcker inte det: ett schackbräde, ett rutnät i ett spel eller en tabell med rader och kolumner behöver två dimensioner."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 40
---
# Tvådimensionella arrayer

En vanlig array är en rad av platser. Ibland räcker inte det: ett schackbräde, ett rutnät i ett spel eller en tabell med rader och kolumner behöver två dimensioner istället för en. I Java löser du det med en array av arrayer, ibland kallad matris.

## När du läst detta ska du kunna

- Skapa en tvådimensionell array och förstå vad `[][]` betyder
- Läsa och skriva en specifik cell med två index
- Välja rätt loop-typ beroende på om du behöver veta positionen eller inte

## Skapa en tvådimensionell array

```java
int[][] matrix = new int[10][10];

matrix[3][4] = 9;
matrix[3][5] = 1;
```

De två hakparenteserna, `[][]`, säger åt Java att skapa två dimensioner istället för en. `new int[10][10]` ger dig 10 rader gånger 10 kolumner, alltså 100 platser totalt, alla `int` och alla satta till standardvärdet `0` från början. En cell adresseras med två index i samma ordning som du skapade den: `matrix[rad][kolumn]`.

Du kan också fylla den direkt när du skapar den:

```java
int[][] lit = { {1, 2, 3}, {4, 5, 6} };
System.out.println(Arrays.deepToString(lit));   // [[1, 2, 3], [4, 5, 6]]
```

Under huven är en tvådimensionell array i Java faktiskt en array vars element är nya arrayer. Det spelar ingen roll i det här avsnittet, men det är hela poängen med [jagged arrays](jagged-arrays.md).

## Loopa igenom en tvådimensionell array

En vanlig `for-each` fungerar, men ger dig bara en rad i taget. Vill du veta positionen på ett värde, eller gruppera utskriften per rad, behöver du en `for`-loop med explicit index. Det betyder två kapslade loopar, en för raden och en för kolumnen inuti den:

```java
for (int rad = 0; rad < 4; rad++) {
    System.out.print("Rad " + rad + ": ");
    for (int kolumn = 0; kolumn < matrix[rad].length; kolumn++) {
        System.out.print(matrix[rad][kolumn] + ",");
    }
    System.out.println();
}
```

Utskrift:

```text
Rad 0: 0,0,0,0,0,0,0,0,0,0,
Rad 1: 0,0,0,0,0,0,0,0,0,0,
Rad 2: 0,0,0,0,0,0,0,0,0,0,
Rad 3: 0,0,0,0,9,1,0,0,0,0,
```

Den yttre loopen går genom raderna, den inre går genom kolumnerna i just den raden, och `System.out.println()` efter den inre loopen bryter av med en radbrytning innan nästa rad börjar. Antalet rader är `matrix.length` och antalet kolumner i en rad är `matrix[rad].length`.

Vill du bara besöka alla värden utan att bry dig om positionen går det bra med en kapslad for-each:

```java
for (int[] rad : matrix) {
    for (int varde : rad) {
        // gör något med varde
    }
}
```

## Praktiskt exempel: Tic Tac Toe

Ett tre-i-rad-bräde är ett klassiskt exempel på en tvådimensionell array i praktiken: tre rader, tre kolumner, en spelmarkering (`'X'`, `'O'` eller tomt) i varje cell.

```java
char[][] brade = new char[3][3];

for (char[] rad : brade) {
    Arrays.fill(rad, ' ');   // tomt bräde från start
}

brade[1][1] = 'X';   // spelare sätter X i mitten
brade[0][2] = 'O';   // motståndaren sätter O uppe till höger
```

Att skriva ut brädet är samma rad/kolumn-loop som tidigare, bara med lite extra formatering:

```java
for (int rad = 0; rad < 3; rad++) {
    for (int kolumn = 0; kolumn < 3; kolumn++) {
        System.out.print(brade[rad][kolumn]);
        if (kolumn < 2) System.out.print("|");
    }
    System.out.println();
    if (rad < 2) System.out.println("-----");
}
```

Utskrift:

```text
 | |O
-----
 |X| 
-----
 | | 
```

Att kolla om någon har vunnit bygger på samma idé som att läsa vilken cell som helst: du jämför tre celler i taget. En rad vinner om alla tre cellerna i den raden är lika och inte tomma:

```java
static boolean radVinner(char[][] brade, int rad) {
    return brade[rad][0] != ' '
        && brade[rad][0] == brade[rad][1]
        && brade[rad][1] == brade[rad][2];
}
```

Samma mönster upprepas för kolumner (`brade[0][kol] == brade[1][kol] == brade[2][kol]`) och de två diagonalerna (`brade[0][0]`, `[1][1]`, `[2][2]` respektive `brade[0][2]`, `[1][1]`, `[2][0]`). Åtta kontroller totalt, alla samma idé: tre celler, samma markering, ingen av dem tom.

Coolt va, ett helt spelbräde i en variabel.

## TL;DR

| Vad | Syntax |
|-----|--------|
| Skapa | `int[][] matrix = new int[rader][kolumner];` |
| Läsa/skriva en cell | `matrix[rad][kolumn]` |
| Loopa utan att bry sig om position | kapslad `for (int[] rad : matrix)` |
| Loopa och veta rad/kolumn | två kapslade `for`-loopar |
| Skriva ut hela matrisen | `Arrays.deepToString(matrix)` |

Vill du ha rader med olika längd (inte alla lika breda) går det också, se [Jagged arrays](jagged-arrays.md). Behöver du en tredje dimension, se [Tredimensionella arrayer](three-dimensional-arrays.md).
