---
title: Statiska variabler
author: Marcus Ackre Medina
description: "En statisk variabel tillhör klassen själv, inte ett objekt. Alla objekt delar på samma värde."
parent: Variabler
nav_order: 180
---
# Statiska variabler

Vanliga variabler tillhör ett objekt. Varje instans av en klass har sin egen kopia. En statisk variabel tillhör klassen själv, och alla instanser delar på samma värde.

```java
class Counter {
    static int totalCreated = 0;

    Counter() {
        totalCreated++;
    }
}

new Counter();
new Counter();
new Counter();

System.out.println(Counter.totalCreated);
```

```text
3
```

Notera att du når den via klassnamnet (`Counter.totalCreated`), inte via ett objekt.

## När du läst detta ska du kunna

- Förklara skillnaden mellan instansvariabel och statisk variabel
- Deklarera och använda `static`-variabler
- Känna till `static final` och när den används
- Se vanliga mönster och vanliga fallgropar

## Grundsyntax

```java
class Example {
    static int sharedVariable = 0;    // Statisk variabel
    int instanceVariable = 0;         // Instansvariabel
}
```

Instansvariabler är unika per objekt. Statiska variabler är gemensamma för alla objekt av klassen.

## static final

`final` gör variabeln till en konstant (se [Konstanter](constants.md)). Behöver värdet beräknas när klassen laddas kan du anropa en metod:

```java
class Config {
    static final String APP_NAME = "MittProgram";
    static final String VERSION = getVersion();   // beräknas när klassen laddas

    static String getVersion() { return "1.0.0"; }
}
```

För mer komplicerad uppsättning finns ett **statiskt initieringsblock**, som körs en gång när klassen först används:

```java
class Registry {
    static final Map<String, Integer> CODES = new HashMap<>();

    static {
        CODES.put("SE", 46);
        CODES.put("NO", 47);
    }
}
```

## Statiska metoder och hjälpklasser

Metoder kan också vara `static`. En samling hjälpmetoder skrivs ofta som en klass som inte går att instansiera, med en privat konstruktor:

```java
final class MathUtils {
    private MathUtils() { }

    static double square(double x) { return x * x; }
    static double cube(double x) { return x * x * x; }
}

System.out.println(MathUtils.square(4));
System.out.println(MathUtils.cube(3));
```

```text
16.0
27.0
```

`Math`, `Objects` och `Collections` i standardbiblioteket är byggda just så. Java har ingen `static class` som C#, så det är konstruktorn som hindrar att någon skapar ett objekt. Mer om statiska metoder finns i [Statiska klasser och metoder](../oop/static-classes-and-methods.md).

## Räknare-mönstret

En vanlig och legitim användning: dela ut löpnummer.

```java
class Product {
    private static int nextId = 1;

    private final int id;
    private final String name;

    Product(String name) {
        this.id = nextId++;
        this.name = name;
    }

    int id() { return id; }
    String name() { return name; }
}

var p1 = new Product("Kaffe");
var p2 = new Product("Te");
var p3 = new Product("Juice");

System.out.println(p1.id() + ": " + p1.name());
System.out.println(p2.id() + ": " + p2.name());
System.out.println(p3.id() + ": " + p3.name());
```

```text
1: Kaffe
2: Te
3: Juice
```

## Fallgropar

**Delat tillstånd kan ge oväntade bieffekter.** Om två delar av koden läser och skriver samma statiska variabel kan de störa varandra.

```java
class Calculator {
    static double result = 0;   // Dålig idé, alla delar delar resultatet
}
```

Föredra att returnera värden från metoder framför att lagra dem i statiska variabler.

**Flera trådar.** Om flera trådar kör samtidigt kan `nextId++` ge två objekt samma id, eftersom `++` inte är en odelbar operation. Använd då `AtomicInteger`:

```java
class SafeCounter {
    private static final AtomicInteger NEXT = new AtomicInteger(1);
    final int id = NEXT.getAndIncrement();
}
```

**Statiska variabler lever hela programmets livstid.** De rensas inte när ett objekt tas bort av garbage collectorn. De finns kvar tills programmet avslutas.

Tänk anslagstavlan i korridoren: alla ser samma, och alla påverkas när någon ändrar.

## TL;DR

Statiska variabler tillhör klassen, inte instansen, och alla objekt delar på samma värde. Använd dem för konstanter (`static final`), räknare och hjälpmetoder. Undvik att lagra föränderligt tillstånd i dem utan genomtänkt anledning, och tänk på trådsäkerhet.
