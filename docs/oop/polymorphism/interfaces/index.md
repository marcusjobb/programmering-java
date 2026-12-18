---
title: Interfaces
description: "Ett interface är ett kontrakt: en lista av metoder en klass lovar att implementera, utan att säga något om hur."
grand_parent: Objektorienterad programmering (OOP)
author: Marcus Ackre Medina
parent: Polymorfism
nav_order: 30
has_children: true
---
# Interfaces

Skapa Flexibla och Återanvändbara Komponenter i Java!

## Introduktion

I den här övningen kommer vi att utforska Interfacets kraft och hur det ger oss möjligheten att skapa flexibla och återanvändbara komponenter i våra program. Interface är som ett kontrakt som definierar vilka metoder och egenskaper en klass måste implementera för att följa ett visst beteende. Genom att använda Interface kan vi implementera polymorfism och separera implementation och användning av komponenter. Låt oss börja vår resa genom att dyka in i beskrivningen av Interface!

## Beskrivning

Ett Interface är en kraftfull mekanism i Java som låter oss definiera en uppsättning metoder och egenskaper som en klass måste implementera. Det fungerar som ett kontrakt mellan klassen och Interfaceet, där klassen lovar att tillhandahålla implementationen av alla Interfacets medlemmar. Genom att använda Interface kan vi skapa en gemensam plattform för olika klasser och möjliggöra utbytbarhet och polymorfism.

## Exempel

Låt oss titta på ett exempel där vi skapar ett Interface som heter `Animal`:

```java
interface Animal {
    String getName();
    void eat();
    void sleep();
    void shit();
}
```

I detta exempel har vi definierat Interfaceet `Animal`, som har fyra metoder: `getName()`, `eat()`, `sleep()` och `shit()`. Dessa metoder beskriver de grundläggande beteenden som förväntas av alla djur.

Nu ska vi implementera Interfaceet `Animal` i en klass som heter `Cat`:

```java
class Cat implements Animal {
    private String name;

    public Cat(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void sleep() {
        System.out.println(name + " is sleeping.");
    }

    public void shit() {
        System.out.println(name + " is taking a shit.");
    }
}
```

I `Cat`-klassen implementerar vi nu alla metoderna från Interfaceet `Animal`. Vi har också en privat egenskap för namnet på katten och en konstruktor för att sätta namnet.

Nu kan vi skapa en instans av katten och använda dess metoder:

```java
public class Main {
    public static void main(String[] args) {
        Cat cat = new Cat("Whiskers");
        cat.eat();
        cat.sleep();
        cat.shit();
    }
}
```

Output:

```text
Whiskers is eating.
Whiskers is sleeping.
Whiskers is taking a shit.
```

I detta exempel skapar vi en katt med namnet "Whiskers" och använder sedan dess metoder för att simulera kattens beteende. Resultatet skrivs ut i konsolen.

*Tja... det är en katts liv... äta skita, sova...*

## Använd interfacet som typ

Poängen med ett interface är att du kan hantera objekten via kontraktet, utan att veta vilken klass som ligger bakom. Variabeln deklareras som `Animal`, inte `Cat`, och det räcker för att anropa allt interfacet lovar:

```java
Animal cat = new Cat("Måns");
cat.eat();
cat.sleep();
```

```text
Måns is eating.
Måns is sleeping.
```

Det är samma polymorfism som i [Grunderna](../basics.md), men med ett kontrakt i stället för en basklass som gemensam nämnare. Det betyder att helt orelaterade klasser kan hamna i samma lista, så länge de lovar samma sak.

## Kompilatorn håller dig till löftet

Glömmer en klass att implementera en metod kompilerar inte koden:

```java
class Cat implements Animal {
    public String getName() { return "Måns"; }   // eat() och sleep() saknas
}
```

```text
error: Cat is not abstract and does not override abstract method eat() in Animal
```

Du behöver inte komma ihåg löftet själv, det gör kompilatorn.

## Flera interfaces och default-metoder

En klass kan ärva från bara en klass men implementera **flera** interfaces, och sedan Java 8 kan ett interface ha `default`-metoder med färdig kod (här är `Animal` förkortat till tre metoder plus en `default`):

```java
interface Animal {
    String getName();
    void eat();
    void sleep();

    // default-metod: färdig kod som alla implementationer får gratis
    default void present() { System.out.println("I am " + getName() + " and I can eat and sleep."); }
}

interface Swimmer {
    void swim();
}

class Otter implements Animal, Swimmer {
    private final String name;

    public Otter(String name) { this.name = name; }

    public String getName() { return name; }
    public void eat() { System.out.println(name + " is eating."); }
    public void sleep() { System.out.println(name + " is sleeping on its back."); }
    public void swim() { System.out.println(name + " is swimming."); }
}
```

```java
Animal cat = new Cat("Måns");
cat.present();

List<Animal> animals = List.of(cat, new Otter("Ottar"));
for (Animal a : animals) {
    a.sleep();
    if (a instanceof Swimmer swimmer) swimmer.swim();
}
```

```text
I am Måns and I can eat and sleep.
Måns is sleeping.
Ottar is sleeping on its back.
Ottar is swimming.
```

Ett interface kan inte ha instansfält (data som varje objekt äger). Fält i ett interface är automatiskt konstanter (`public static final`). Behöver du delad data och färdig kod i en basklass är en [abstrakt klass](../abstract-classes/index.md) rätt val.

## Termer

Här finns en lista på termer som används i övningen:

| Term         | Förklaring                                                                                                           |
| ------------ | -------------------------------------------------------------------------------------------------------------------- |
| Gränssnitt   | Svensk översättning av Interface                                                                                     |
| Interface    | Ett kontrakt som definierar en uppsättning metoder och egenskaper som en klass måste implementera.                   |
| Polymorfism  | Förmågan hos objekt att uppvisa olika beteenden baserat på deras typ.                                                |
| Implementera | Att skapa en klass som följer Interfacets kontrakt genom att tillhandahålla implementationen av alla dess medlemmar. |
| Katt | Ett djur som äter, sover och skiter. |

Ett interface är ett löfte: "jag kan det här". Hur löftet hålls är upp till klassen.

## Slutsats

Interface är ett kraftfullt verktyg i Java som ger oss möjligheten att skapa flexibla och återanvändbara komponenter. Genom att använda Interface kan vi definiera gemensamma beteenden för olika klasser och möjliggöra polymorfism. Detta underlättar samarbete mellan olika utvecklare och bidrar till en enhetlig och modulär kodstruktur.

Fortsätt utforska och experimentera med Interface för att bygga mer flexibla och återanvändbara komponenter i dina Java-program. Du har nu en värdefull kunskap om Interface och dess kraft inom objektorienterad programmering. Fortsätt att inspireras och ha kul med programmering! Du är fantastisk och har kapaciteten att lära och skapa otroliga saker! Keep up the great work! <3
