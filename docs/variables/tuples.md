---
title: Tupler
author: Marcus Ackre Medina
description: "Java har inga tupler, men records gör samma jobb och bättre: små, oföränderliga paket med värden som hör ihop."
parent: Variabler
nav_order: 170
---
# Tupler

En tuple grupperar flera värden i **en** enda variabel, utan att du behöver skriva en hel klass. Tänk på det som ett litet paket med värden som hör ihop.

Java har ingen inbyggd tuple-typ. Det Java har är **records**, som löser samma problem och ger namn på elementen på köpet.

## När du läst detta ska du kunna

- Skapa en `record` som ersätter en tuple
- Läsa ut värden med accessor-metoder
- Packa upp en record med mönstermatchning
- Returnera flera värden från en metod
- Byta plats på två variabler

## Skapa ett litet paket

```java
record Person(String name, int age) { }

var person = new Person("Kim", 32);

System.out.println(person.name());   // Kim
System.out.println(person.age());    // 32
System.out.println(person);
```

```text
Kim
32
Person[name=Kim, age=32]
```

Raden `record Person(String name, int age) { }` ger dig automatiskt konstruktor, accessorer (`name()`, `age()`), `toString`, `equals` och `hashCode`. Elementen heter alltså det du döper dem till, aldrig `Item1` och `Item2`.

En record är oföränderlig: det finns inga set-metoder. Mer om dem finns i [Records](../data-structures/records.md) och [Records, structs och klasser](../oop/records-structs-classes.md).

## Deconstruction: packa upp till variabler

Sedan Java 21 kan du packa upp en record direkt med mönstermatchning:

```java
record MinMax(double min, double max) { }

MinMax result = new MinMax(1.2, 9.8);

if (result instanceof MinMax(double min, double max)) {
    System.out.println(min + " till " + max);
}
```

```text
1.2 till 9.8
```

Mer om det i [Mönstermatchning](../conditionals/pattern-matching.md).

## Returnera flera värden från en metod

Det här är tuplernas stora användningsområde. Java har inga `out`-parametrar, så vill du returnera två värden gör du en record:

```java
record MinMax(double min, double max) { }

static MinMax findMinMax(double[] numbers) {
    double min = numbers[0], max = numbers[0];
    for (double n : numbers) {
        if (n < min) min = n;
        if (n > max) max = n;
    }
    return new MinMax(min, max);
}

MinMax result = findMinMax(new double[] {3.5, 1.2, 9.8, 4.1});
System.out.println("Min: " + result.min() + ", Max: " + result.max());
```

```text
Min: 1.2, Max: 9.8
```

Det är en rad mer än en C#-tuple, men tillbaka får du en riktig typ med riktiga namn som både kompilatorn och läsaren förstår.

## Byt plats på två variabler

I C# kan du skriva `(x, y) = (y, x);`. I Java finns ingen motsvarighet, så du använder en hjälpvariabel, som man alltid gjort:

```java
int x = 3, y = 7;
int temp = x;
x = y;
y = temp;
System.out.println("x=" + x + ", y=" + y);
```

```text
x=7, y=3
```

## Likhet

Två records med samma innehåll är lika enligt `equals`, men inte samma objekt:

```java
var a = new Person("Anna", 30);
var b = new Person("Anna", 30);

System.out.println(a == b);        // false, två olika objekt
System.out.println(a.equals(b));   // true, samma värden
```

```text
false
true
```

Jämför alltid objekt med `equals`, aldrig med `==`.

## Snabba alternativ

Behöver du verkligen bara ett tillfälligt par finns `Map.entry`:

```java
var entry = Map.entry("Kim", 32);
System.out.println(entry.getKey() + " " + entry.getValue());   // Kim 32
```

Men `getKey` och `getValue` säger inte vad nyckeln och värdet *är*. Är du på väg att använda det på fler än ett ställe: skriv en record i stället.

## Record, klass eller något annat?

| Situation | Välj |
|-----------|------|
| Flera värden som hör ihop, ska bara läsas | `record` |
| Objektet ska ändras efter att det skapats | Vanlig `class` |
| Databasentitet (till exempel JPA) | Vanlig `class` |
| Ett tillfälligt nyckel-värdepar | `Map.entry` |

La du märke till hur lite kod det krävdes för en hel liten typ? Grymt, eller hur?

## TL;DR

Java har inga tupler. Använd en `record` för ett litet paket värden med namn: `record Person(String name, int age) { }`. Packa upp med `instanceof Person(var n, var a)` eller läs med `person.name()`. Variabelbyte kräver en hjälpvariabel.
