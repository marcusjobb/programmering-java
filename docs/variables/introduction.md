---
title: Introduktion till variabler
author: Marcus Ackre Medina
description: "En variabel är en behållare som lagrar data. I Java måste varje variabel ha en typ."
parent: Variabler
nav_order: 10
---
# Introduktion till variabler

En variabel är en behållare som används för att lagra data. I Java måste alla variabler deklareras innan de kan användas. Det innebär att du måste ange vilken typ av data variabeln ska lagra.

```mermaid
graph LR
A[Variabel] --> B[Deklarera]
B --> C[Initiera]
```

## Exempel

```java
// Deklarera och initiera en variabel av typen int.
int number = 1138;

// Deklarera och initiera en variabel av typen String.
String name = "Obi Wan Kenobi";

// Deklarera och initiera en variabel av typen boolean.
boolean isJedi = true;

// Deklarera och initiera en variabel av typen double.
double pi = 3.14;

// Deklarera och initiera en variabel av typen char.
char letter = 'J';
```

Här har vi deklarerat fem variabler. Den första är en `int`, som lagrar heltal. Den andra är en `String`, som lagrar text. Den tredje är en `boolean`, som lagrar sant eller falskt. Den fjärde är en `double`, som lagrar decimaltal. Den femte är en `char`, som lagrar ett enda tecken.

Skriver vi ut dem får vi:

```text
1138 Obi Wan Kenobi true 3.14 J
```

Variabelnamn skrivs i camelCase i Java: `nameForCat`, inte `Name_For_Cat`. Läs mer om det i [Variabler](index.md).

---
Nu har du verktygen. Använd dem, missbruka dem, lär dig av misstagen. Det är vägen.
