---
title: UML-klassdiagram
description: "UML (Unified Modeling Language) är ett gemensamt språk för att rita klasser och relationer — utan att skriva kod. Det används för att planera design och…"
parent: Diagram
nav_order: 20
---
# UML-klassdiagram

UML (Unified Modeling Language) är ett gemensamt språk för att rita klasser och relationer — utan att skriva kod. Det används för att planera design och kommunicera med andra utvecklare.

> **Testa själv:** [mermaid.live](https://mermaid.live) — klistra in valfritt diagram och redigera i realtid.

## När du läst detta ska du kunna

- Rita ett UML-klassdiagram för en enkel klass
- Tolka synlighetssymbolerna `+` och `-`
- Rita relationer mellan klasser (association, komposition, arv)
- Förklara multiplicitet (1:1, 1:N, N:M)

## En klass i UML

En klass ritas som en ruta med tre sektioner: klassnamn, fält och metoder.

```mermaid
classDiagram
    class BankAccount {
        -String owner
        -double balance
        -boolean isActive
        +BankAccount(owner, startBalance)
        +deposit(amount)
        +withdraw(amount) boolean
        +display()
    }
```

| Tecken | Betydelse |
|--------|---------|
| `-` | `private` — bara klassen kan nå det |
| `+` | `public` — synligt utifrån |
| `#` | `protected` — synligt i subklasser |

## Från UML till Java

Samma information — olika form:

```java
public class BankAccount {
    private String owner;
    private double balance;
    private boolean isActive;

    public BankAccount(String owner, double startBalance) { ... }
    public void deposit(double amount) { ... }
    public boolean withdraw(double amount) { ... }
    public void display() { ... }
}
```

Rita UML-diagrammet INNAN du öppnar VS Code. Det tvingar dig att tänka igenom designen.

## Relationer

### Association — använder

En `Order` känner till en `Customer`. Pilen pekar mot den klass som används.

```mermaid
classDiagram
    Order --> Customer : använder
    class Order
    class Customer
```

I Java syns associationen som ett fält — `Order` håller en referens till ett `Customer`-objekt:

```java
public class Order {
    private int id;
    private Customer customer;  // referens till en annan klass

    // getters och setters
}

public class Customer {
    private String name;
    private String email;

    // getters och setters
}
```

Typen och fältnamnet liknar ofta varandra (`Customer customer`) — typen är klassen, namnet är vad du kallar den i `Order`. Java skiljer på stor och liten bokstav, så båda får plats.

### Komposition — äger (stark)

Motorn existerar bara som del av bilen. Om bilen försvinner försvinner motorn. Fylld romb på ägarens sida.

```mermaid
classDiagram
    Car *-- Engine
    class Car
    class Engine
```

I Java skapar ägaren objektet själv — `Engine` föds och dör med `Car`:

```java
public class Car {
    private final Engine engine = new Engine();  // Car äger och skapar Engine
}

public class Engine {
    private int horsePower;
}
```

### Aggregation — har (svag)

Spellistan innehåller låtar, men låtarna existerar även utan spellistan. Öppen romb.

```mermaid
classDiagram
    Playlist o-- Song
    class Playlist
    class Song
```

I Java tar ägaren emot objekt utifrån — `Song` existerar oberoende och läggs bara till i listan:

```java
public class Playlist {
    private final List<Song> songs = new ArrayList<>();  // Song skapas utanför

    public void add(Song song) { songs.add(song); }
}

public class Song {
    private String title;
    private String artist;
}
```

### Arv — är en

`Dog` ärver från `Animal`. Pil med öppen triangel mot basklassen.

```mermaid
classDiagram
    Animal <|-- Dog
    class Animal
    class Dog
```

I Java skrivs arv med `extends` — `Dog` får alla medlemmar från `Animal` och kan lägga till egna:

```java
public class Animal {
    protected String name;

    public Animal(String name) { this.name = name; }

    public void eat() { System.out.println(name + " äter."); }
}

public class Dog extends Animal {  // Dog är en Animal
    public Dog(String name) { super(name); }

    public void bark() { System.out.println("Voff!"); }
}

// Användning
Dog dog = new Dog("Fido");
dog.eat();   // ärvd från Animal
dog.bark();  // Dogs egen
```

## Multiplicitet

Multiplicitet beskriver hur många objekt som kan vara inblandade i en relation:

| Notation | Betydelse |
|----------|-----------|
| `1` | Exakt en |
| `0..1` | Noll eller en |
| `*` | Noll till många |
| `1..*` | En till många (minst en) |

### Exempel — Bibliotek

```mermaid
classDiagram
    Member "1" --> "*" Loan : lånar
    Loan "*" --> "1" Book : refererar
    class Member {
        -int id
        -String name
        +borrow()
    }
    class Loan {
        -Date loanDate
        -Date returnDate
    }
    class Book {
        -String title
        -String isbn
        +getInfo()
    }
```

- En `Member` kan ha noll till många `Loan`
- Ett `Loan` tillhör exakt en `Member` och refererar exakt en `Book`
- En `Book` kan vara inblandad i många `Loan`

## Verktyg

| Verktyg | Typ | Pris |
|---------|-----|------|
| [Mermaid Live](https://mermaid.live) | I webbläsaren, kod → diagram | Gratis |
| draw.io | Online / offline | Gratis |
| PlantUML | Kod-baserad (text → diagram) | Gratis |
| Lucidchart | Online | Freemium |
| IntelliJ IDEA | Diagram över klasser (Ultimate) | Betald, ingår i Ultimate |

### Mermaid i Markdown

Mermaid renderas automatiskt på GitHub, i Obsidian och på den här sidan. Skriv ett block med ` ```mermaid ` och diagrammet ritas upp direkt.

```mermaid
classDiagram
    class BankAccount {
        -String owner
        -double balance
        +deposit(amount)
        +withdraw(amount) boolean
    }
    class Customer {
        +String name
        +String email
    }
    BankAccount --> Customer : ägs av
```

Det behöver inte bli snyggt. En servett och tre rutor har startat många bra program.

## TL;DR

UML-klassdiagram = ritning av klasser. Rita den innan du kodar — inte efter.

| Symbol i Mermaid | Betyder |
|------------------|---------|
| `-` i klass | private |
| `+` i klass | public |
| `-->` | association (använder) |
| `*--` | komposition (äger, stark) |
| `o--` | aggregation (har, svag) |
| `<\|--` | arv (är en) |
| `"1" --> "*"` | multiplicitet |
