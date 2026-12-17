---
title: Konstruktoröverlagring
description: "En klass kan ha flera konstruktorer med olika parametrar — precis som metoder kan överlagras. Det låter dig skapa objekt på olika sätt utan att tvinga anroparen att ange allt varje gång."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 40
---
# Konstruktoröverlagring

En klass kan ha flera konstruktorer med olika parametrar — precis som metoder kan överlagras. Det låter dig skapa objekt på olika sätt utan att tvinga anroparen att ange allt varje gång.

Metodöverlagring i allmänhet behandlas i [Metoder](../methods/index.md).

## När du läst detta ska du kunna

- Skriva en klass med flera konstruktorer
- Använda `this(...)` för att kedja konstruktorer
- Förklara varför konstruktoröverlagring minskar kodduplicering

## Grundexempel — Point

```java
static class Point {
    final int x;
    final int y;

    Point()             { this(0, 0); }    // origo
    Point(int xy)       { this(xy, xy); }  // diagonal
    Point(int x, int y) { this.x = x; this.y = y; }  // fullständig
}

Point origin   = new Point();      // (0, 0)
Point diagonal = new Point(5);     // (5, 5)
Point specific = new Point(3, 7);  // (3, 7)
```

`this(...)` anropar en annan konstruktor i samma klass — logiken för att sätta `x` och `y` finns bara på ett ställe.

## Praktiskt exempel — Person

```java
public class Person {
    private final String name;
    private final int age;
    private final String role;

    public Person(String name) { this(name, 0); }

    public Person(String name, int age) { this(name, age, "user"); }

    public Person(String name, int age, String role) {
        if (age < 0) {
            throw new IllegalArgumentException("Ålder kan inte vara negativ");
        }
        this.name = name;
        this.age = age;
        this.role = role;
    }
}

Person guest  = new Person("Björn");
Person member = new Person("Anna", 28);
Person admin  = new Person("Clara", 35, "admin");
```

Den fullständiga konstruktorn innehåller all logik, även valideringen. De kortare är bekväma ingångar. Utskrift med en `toString()` som visar fälten:

```
Anna, 0, user
Björn, 30, user
Clara, 35, admin
```

## Konstruktorkedja — varför?

Utan kedja dupliceras logiken:

```java
// Fel sätt — logiken upprepas
public Person(String name) {
    this.name = name;
    this.age = 0;
    this.role = "user";
}

public Person(String name, int age) {
    this.name = name;     // ← duplicerat
    this.age = age;
    this.role = "user";   // ← duplicerat
}
```

Med `this(...)` lever logiken på ett ställe, och en ny regel (som kontrollen av åldern) behöver bara skrivas en gång.

## Overloading vs Override

| Begrepp | Innebär | Nyckelord |
|---------|---------|-----------|
| Överlagring (overloading) | Flera konstruktorer/metoder med **olika parametrar** i **samma klass** | — |
| Överskuggning (overriding) | Subklass byter ut en metods **implementation** | `@Override` |

Se [Arv](inheritance.md) för mer om `@Override`.

Som en kaffebeställning: "en kaffe" går bra, "en kaffe med havremjölk, extra stor" går också bra.

## TL;DR

Konstruktoröverlagring = flera `new`-varianter. Koppla dem med `this(...)` så logiken lever på ett ställe.
