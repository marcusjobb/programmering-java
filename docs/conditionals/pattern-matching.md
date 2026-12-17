---
title: Mönstermatchning
author: Marcus Ackre Medina
description: "Mönstermatchning i Java: instanceof med variabel, switch med typer, record-mönster och when-villkor (Java 21)."
parent: If
nav_order: 30
---
# Mönstermatchning

Mönstermatchning låter dig kontrollera typ, struktur och värden hos ett objekt i ett enda uttryck. Det ersätter långa `if/else`-kedjor och typgjutningar med kod som läses nästan som naturligt språk. Allt på den här sidan fungerar i Java 21 (LTS).

## När du läst detta ska du kunna

- Använda `instanceof` med mönstervariabel
- Skriva `switch` över typer, inklusive `null`
- Plocka isär records med record-mönster
- Lägga till extra villkor med `when`
- Veta vad Java inte har jämfört med C#

## instanceof med variabel (Java 16)

`instanceof` kontrollerar om ett objekt är av en viss typ och binder det till en variabel i samma steg:

```java
Object value = 42;

if (value instanceof Integer number) {
    System.out.println("Heltalet är " + number * 2);   // 84
}
```

Tidigare behövdes en explicit cast på en andra rad:

```java
if (value instanceof Integer) {
    Integer number2 = (Integer) value;   // explicit cast
    System.out.println(number2 * 2);
}
```

Variabeln gäller bara där kompilatorn vet att den matchade. Det går även bakvänt:

```java
if (!(value instanceof String s)) {
    System.out.println("inte en sträng");   // här finns inget s
}
// efter if-satsen känner kompilatorn till vad som gäller
```

## Typer i switch (Java 21)

I en `switch` kan varje `case` vara en typ:

```java
static String describe(Object obj) {
    return switch (obj) {
        case null -> "null";
        case Integer n -> "Heltal: " + n;
        case Double d -> String.format(Locale.US, "Decimaltal: %.2f", d);
        case String s -> "Sträng med " + s.length() + " tecken";
        default -> "Okänd typ";
    };
}

System.out.println(describe(42));
System.out.println(describe(3.14));
System.out.println(describe("hej"));
System.out.println(describe(null));
System.out.println(describe(new int[0]));
```

```text
Heltal: 42
Decimaltal: 3.14
Sträng med 3 tecken
null
Okänd typ
```

Utan `case null` kastar en `switch` en `NullPointerException` om värdet är `null`. Kompilatorn letar uppifrån och väljer den första raden som matchar. Hamnar en generell typ före en specifik klagar den på att den specifika aldrig kan nås.

## Förseglade typer: kompilatorn kontrollerar åt dig

Kombinera `switch` med [sealed](../oop/sealed.md) så vet kompilatorn att alla fall är täckta, och du slipper `default`:

```java
sealed interface Shape permits Circle, Square, Rect { }
record Circle(double r) implements Shape { }
record Square(double side) implements Shape { }
record Rect(double w, double h) implements Shape { }

static double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Square q -> q.side() * q.side();
        case Rect(double w, double h) -> w * h;
    };
}
```

Lägger du till en fjärde form och glömmer den här, vägrar koden kompilera. Det är en av de mest värdefulla delarna av mönstermatchning.

## Record-mönster

Som du såg i sista raden ovan kan man plocka isär en record direkt i mönstret: `Rect(double w, double h)`. Det kallas ett record-mönster. Det fungerar även i `instanceof`:

```java
Object o = new Rect(2, 3);

if (o instanceof Rect(double w, double h) && w < h) {
    System.out.println("Hög rektangel " + w + "x" + h);
}
```

```text
Hög rektangel 2.0x3.0
```

Mönster kan nästlas, och `var` låter kompilatorn räkna ut typen på delarna, som `Order(var c, var t, var paid)` nedan.

## Guard-sats: when

`when` lägger till ett extra villkor som inte kan uttryckas i mönstret själv. Det ersätter C#:s relationsmönster (`> 10`) och logiska mönster (`and`, `or`):

```java
record Order(String customer, double total, boolean isPaid) { }

static String status(Order o) {
    return switch (o) {
        case Order(var c, var t, var paid) when paid && t > 10_000 -> "Stor betald order";
        case Order(var c, var t, var paid) when paid -> "Betald";
        case Order(var c, var t, var paid) when t > 5_000 -> "Stor obetald, kontakta kund";
        case Order other -> "Obetald";
    };
}

System.out.println(status(new Order("Anna", 15_000, true)));
System.out.println(status(new Order("Bo", 6_000, false)));
```

```text
Stor betald order
Stor obetald, kontakta kund
```

Ordningen spelar roll: det första som matchar vinner. Samma teknik ger kvadranter:

```java
record Point(int x, int y) { }

static String quadrant(Point p) {
    return switch (p) {
        case Point(int x, int y) when x == 0 && y == 0 -> "Origo";
        case Point(int x, int y) when x > 0 && y > 0 -> "Kvadrant I";
        case Point(int x, int y) when x < 0 && y > 0 -> "Kvadrant II";
        case Point(int x, int y) when x < 0 && y < 0 -> "Kvadrant III";
        case Point(int x, int y) when x > 0 && y < 0 -> "Kvadrant IV";
        case Point other -> "På en axel";
    };
}
```

```text
Kvadrant I, Kvadrant II, Origo, På en axel
```

(Utskriften visar `quadrant` för punkterna (3, 4), (-1, 2), (0, 0) och (0, 5).)

## Gränser för primitiva typer

Du kan inte skriva `case Integer s when s >= 90` i en `switch` över en `int`. Det ger kompileringsfel i Java 21 ("pattern of type Integer is not applicable at int"). Vill du använda `when` med tal, lägg talet i ett `Integer`-objekt:

```java
static String grade(Integer score) {
    return switch (score) {
        case Integer s when s >= 90 -> "A";
        case Integer s when s >= 80 -> "B";
        default -> "F";
    };
}
```

Kunde du inte bara skrivit `if (score >= 90)`? Jo. För siffror och intervall är `if` oftast enklare. Använd mönster där de glänser: typer och records.

## Vad Java inte har (ännu)

| C# | Java 21 |
|----|---------|
| Relationsmönster `>= 90` | `when s >= 90` |
| `and`, `or`, `not` | `when` och `&&`, `||`, `!` |
| List patterns `[first, .., last]` | Finns inte |
| Mönster för primitiva typer | Förhandsfunktion i nyare versioner, ej i 21 |
| Namnlösa mönster `_` | Java 22 och senare |

Ser det nästan ut som vanliga meningar? Det är meningen. Läs det högt så hör du.

## TL;DR

| Mönster | Syntax | Matchar |
|---------|--------|---------|
| Typ | `obj instanceof String s` | Typ + binder variabel |
| Typ i switch | `case String s ->` | Typ i en switch |
| Record | `case Point(int x, int y) ->` | Delarna i en record |
| Null | `case null ->` | `null` |
| Guard | `when villkor` | Extra villkor som inte ryms i mönstret |

Mönstermatchning ersätter `if/else if`-kedjor och typgjutningar med läsbar kod, och med `sealed` får du kompilatorns hjälp att täcka alla fall.
