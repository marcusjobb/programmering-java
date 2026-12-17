---
title: Tredimensionella arrayer
description: "Samma idé som en tvådimensionell array, fast med ytterligare ett steg: en tredje dimension utöver rad och kolumn. Tänk en Rubiks kub eller flera våningar av samma rutnät."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 50
---
# Tredimensionella arrayer

Samma idé som en [tvådimensionell array](two-dimensional-arrays.md), fast med ytterligare ett steg: en tredje dimension utöver rad och kolumn. Tänk en Rubiks kub, ett voxel-baserat 3D-rutnät i ett spel, eller flera "våningar" av samma 2D-rutnät staplade på varandra.

## När du läst detta ska du kunna

- Skapa en tredimensionell array och förstå vad `[][][]` betyder
- Läsa och skriva en cell med tre index
- Loopa igenom alla tre dimensioner med kapslade loopar

## Skapa en tredimensionell array

```java
int[][][] rymd = new int[4][4][4];

rymd[1][2][3] = 7;
```

Ett hakparentespar till, `[][][]` istället för `[][]`, lägger till ytterligare en dimension. `new int[4][4][4]` ger dig 4×4×4 = 64 platser, alla `int`, alla satta till `0` från start. En cell adresseras med tre index i samma ordning du skapade dimensionerna i: `rymd[x][y][z]`. Tänk `x` och `y` som rad och kolumn precis som i den tvådimensionella varianten, och `z` som "vilken våning" eller "vilket lager".

## Loopa igenom alla tre dimensioner

Precis som en tvådimensionell array kräver två kapslade `for`-loopar för full kontroll, kräver en tredimensionell array tre, en för varje dimension:

```java
for (int x = 0; x < 4; x++) {
    for (int y = 0; y < 4; y++) {
        for (int z = 0; z < 4; z++) {
            System.out.print(rymd[x][y][z] + " ");
        }
        System.out.println();
    }
    System.out.println("--- nästa lager ---");
}
```

Utskriften för de två första lagren (`x = 0` och `x = 1`):

```text
0 0 0 0 
0 0 0 0 
0 0 0 0 
0 0 0 0 
--- nästa lager ---
0 0 0 0 
0 0 0 0 
0 0 0 7 
0 0 0 0 
--- nästa lager ---
```

Innersta loopen (`z`) går genom ett enda "streck" i djupled, mellersta loopen (`y`) går genom raderna i ett lager, och yttersta loopen (`x`) går genom lagren själva. Samma mönster som den tvådimensionella arrayen, bara en nivå djupare. Lägg märke till `7:an` på lager 1, rad 2, plats 3, precis där vi la den.

## Är det här verkligen vanligt?

Inte i vardagskod. De flesta program klarar sig med en eller två dimensioner. Tredimensionella arrayer dyker upp i mer specialiserade sammanhang: 3D-spel och simuleringar, voxel-grafik (tänk Minecraft), bildbehandling med flera kanaler eller vetenskapliga beräkningar med tre fysiska axlar. Om du känner att du behöver fler än tre dimensioner är det oftast ett tecken på att en annan datastruktur (till exempel en `Map` med en sammansatt nyckel, som en [record](records.md)) skulle vara tydligare.

Börjar hjärnan protestera? Tänk hus, våning, rum.

## TL;DR

| Vad | Syntax |
|-----|--------|
| Skapa | `int[][][] rymd = new int[x][y][z];` |
| Läsa/skriva en cell | `rymd[x][y][z]` |
| Loopa och besöka varje cell | tre kapslade `for`-loopar |
