---
title: Decimaltal
author: Marcus Ackre Medina
description: "float, double och BigDecimal lagrar alla tal med decimaler, men på olika sätt."
parent: Variabler
nav_order: 100
---
# Decimaltal

Java har tre vanliga sätt att lagra tal med decimaler, och de skiljer sig i **hur** de lagrar värdet, inte bara i storlek.

| Typ | Storlek | Precision | Används för |
|---|---|---|---|
| `float` | 4 byte | ca 6–9 signifikanta siffror | Grafik, där hastighet väger tyngre än exakthet |
| `double` | 8 byte | ca 15–17 signifikanta siffror | Standardvalet: matematik, koordinater |
| `BigDecimal` | varierar (en klass) | så många siffror du vill, exakt i bas 10 | Pengar, skatter, allt där varje öre måste stämma |

```java
float small = 3.14f;                       // f-suffix krävs, annars tolkas talet som double
double more = 3.14159265358979;
BigDecimal price = new BigDecimal("199.90"); // skriv talet som text
```

Till skillnad från C# finns ingen inbyggd `decimal`-typ. `BigDecimal` är en vanlig klass och måste importeras med `import java.math.BigDecimal;`.

Läs mer: [double och float](double-float.md) och [decimal och BigDecimal](decimal.md).

## Varför finns det tre, räcker inte en?

`float` och `double` lagrar tal enligt en internationell standard (IEEE 754) byggd för **snabbhet**, inte exakthet. Samma avvägning görs i nästan alla programmeringsspråk. Det gör dem perfekta för fysik i ett spel, där en mikroskopisk avrundning aldrig syns, men olämpliga för pengar.

```java
double a = 0.1;
double b = 0.2;
System.out.println(a + b == 0.3);   // false!
System.out.println(a + b);          // 0.30000000000000004
```

```text
false
0.30000000000000004
```

`0.1` går inte att representera exakt i binärt, precis som `1/3` inte går att skriva exakt som ett decimaltal (`0.333...`). Vill du se hur långt ifrån `0.1` är kan du fråga: `new BigDecimal(0.1)` skriver ut `0.1000000000000000055511151231257827021181583404541015625`.

`BigDecimal` löser det genom att lagra tal i bas 10, till priset av mer minne och långsammare beräkningar:

```java
BigDecimal c = new BigDecimal("0.1");
BigDecimal d = new BigDecimal("0.2");
System.out.println(c.add(d).equals(new BigDecimal("0.3")));   // true
```

```text
true
```

Notera att det inte går att skriva `c + d`. Java har ingen operatoröverlagring, så räkneoperationer görs med metoder: `add`, `subtract`, `multiply` och `divide`.

## Tumregeln

**Pengar: alltid `BigDecimal`.** Allt annat med decimaler: `double`, om du inte har en specifik anledning att välja `float`.

```java
BigDecimal total = BigDecimal.ZERO;
total = total.add(new BigDecimal("199.90"));
total = total.add(new BigDecimal("49.90"));
System.out.println(total);   // 249.80, exakt, ingen avrundningsdrift
```

```text
249.80
```

Metoderna ändrar inte objektet utan returnerar ett nytt, så resultatet måste tilldelas tillbaka. Glömmer du `total =` händer ingenting.

## Jämföra decimaltal säkert

Eftersom `double` kan ha mikroskopiska avrundningsfel jämför du dem sällan med `==`. Kolla i stället om skillnaden är mindre än en liten tolerans:

```java
double x = 0.1 + 0.2;
double y = 0.3;

boolean closeEnough = Math.abs(x - y) < 0.0001;
System.out.println(closeEnough);   // true
```

```text
true
```

Pengar? `BigDecimal`. Glöm inte det, bokföringen är inte lika förlåtande som en spelmotor.

## Obligatorisk dad-joke

Varför litade ingen på `double` när det gällde pengar?

Den kunde aldrig lova att 0.1 + 0.2 faktiskt blev exakt 0.3.
