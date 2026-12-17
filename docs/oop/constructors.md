---
title: Konstruktorer
description: "En konstruktor är den metod som körs när ett objekt skapas. Den ser till att objektet startar i ett giltigt tillstånd."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 30
---
# Konstruktorer

En konstruktor är den metod som körs när ett objekt skapas. Den ser till att objektet startar i ett giltigt tillstånd.

## När du läst detta ska du kunna

- Förklara vad en konstruktor är och när den körs
- Skriva en standardkonstruktor och en parametriserad konstruktor
- Använda konstruktoröverlagring (flera konstruktorer)
- Använda `this(...)` för att anropa en annan konstruktor i samma klass
- Förklara varför Java saknar "object initializer" och vad du gör i stället (builder, kompakt record-konstruktor)

## Vad är en konstruktor?

En konstruktor ser ut som en metod men har alltid **samma namn som klassen** och har **inget returvärde** — inte ens `void`.

```java
public class Car {
    private final String brand;
    private final int modelYear;

    // Konstruktor – körs när "new Car(...)" anropas
    public Car(String brand, int modelYear) {
        this.brand = brand;
        this.modelYear = modelYear;
    }

    public String getBrand() { return brand; }
    public int getModelYear() { return modelYear; }
}

Car car = new Car("Volvo", 2020);
System.out.println(car.getBrand());      // Volvo
System.out.println(car.getModelYear());  // 2020
```

`this.brand = brand;` behövs eftersom parametern och fältet heter likadant. `this` pekar på objektet som just skapas.

## Standardkonstruktor (ingen parameter)

Om klassen inte definierar någon konstruktor alls lägger kompilatorn till en tom standardkonstruktor. Skriver du en egen konstruktor med parametrar försvinner den — vill du ha båda måste du skriva ut dem.

```java
static class Plain {
    String brand = "Okänt";
}

static class WithParam {
    String brand;
    WithParam(String brand) { this.brand = brand; }
    // vill vi ha båda måste vi skriva ut dem
    WithParam() { this("Okänt"); }
}

Plain p = new Plain();   // kompilatorn la till en tom konstruktor åt oss
System.out.println(p.brand);                       // Okänt
System.out.println(new WithParam().brand);         // Okänt
System.out.println(new WithParam("Saab").brand);   // Saab
```

## Konstruktoröverlagring

Du kan ha flera konstruktorer med olika parameterlistor. Java väljer rätt utifrån vilka argument du skickar med. Mer om det i [Konstruktoröverlagring](constructor-overloading.md).

## Anropa annan konstruktor med `this(...)`

I stället för att upprepa initieringskod låter du en konstruktor anropa en annan i samma klass med `this(...)`. Anropet måste vara **första raden** i konstruktorn.

```java
public class Person {
    private final String name;
    private final int age;

    // Huvudkonstruktor som gör jobbet
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Delegerar till huvudkonstruktorn med ett standardvärde
    public Person(String name) { this(name, 0); }
}
```

## Ingen object initializer — använd builder

Java har ingen syntax för att sätta fält direkt vid `new`. Har en klass många värden är en **builder** ett vanligt alternativ till en konstruktor med tio parametrar:

```java
Book book = new Book.Builder().title("Dune").author("Herbert").year(1965).build();
System.out.println(book);   // Dune av Herbert (1965)
```

Varje metod i buildern sätter ett värde och returnerar buildern själv, så anropen kan kedjas. `build()` skapar det färdiga objektet, och objektet kan vara oföränderligt (`final`-fält). Konstruktorn är fortfarande dörrvakten: kontrollera värdena i `build()` innan du släpper in objektet.

## Records — konstruktorn på rubriken

Det som i andra språk kallas primärkonstruktor har Java i `record`: komponenterna står på rubriken och konstruktorn skapas åt dig. Vill du validera skriver du en **kompakt konstruktor** utan parameterlista:

```java
record Coordinate(int x, int y) {
    Coordinate {
        if (x < 0 || y < 0) throw new IllegalArgumentException("Negativ koordinat");
    }
}

System.out.println(new Coordinate(3, 7));   // Coordinate[x=3, y=7]
new Coordinate(-1, 2);                      // IllegalArgumentException: Negativ koordinat
```

Fälten tilldelas automatiskt när den kompakta konstruktorn är klar. Läs mer i [Record i Java](../data-structures/records.md).

Glöm inte att konstruktorn är dörrvakten: släpp aldrig in ett halvfärdigt objekt.

## TL;DR

| Variant | Syntax | Används när |
|---------|--------|-------------|
| Standardkonstruktor | `public Class() { }` | Objektet kan skapas utan argument |
| Parametriserad | `public Class(Type param) { }` | Argumenten krävs för giltigt objekt |
| Överlagring | Flera konstruktorer | Olika kombinationer av argument |
| `this(...)` | Delegerar till annan konstruktor | Undvika upprepning |
| Builder | `new Class.Builder().x(1).build()` | Många valfria värden |
| Record | `record Point(int x, int y) { }` | Oföränderlig data, kompakt konstruktor för validering |
