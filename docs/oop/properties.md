---
title: Properties och getters/setters
description: "Java har inga properties som i C#. Du får samma kontroll med privata fält, getters och setters — och med records när datan inte ska ändras."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 50
---
# Properties och getters/setters

Java har inga properties som i C#. Du får samma kontroll med privata fält, getters och setters — och med records när datan inte ska ändras.

## När du läst detta ska du kunna

- Förklara varför ett publikt fält är en dålig idé
- Skriva getters och setters enligt Javas namnkonvention
- Begränsa skrivåtkomst genom att utelämna settern eller använda `final`
- Skriva beräknade värden som getters utan fält
- Validera i en setter
- Använda `record` för oföränderliga värden

## Fält vs getter/setter

```java
// Fält — direkt exponering, ingen kontroll
public class Product {
    public double price;       // farligt — vem som helst kan sätta -99
}
```

Löser vi det med en privat variabel och två metoder får vi kontroll över både läsning och skrivning:

```java
public class Person {
    private String name;   // fältet är privat

    public String getName() {        // getter
        return name;
    }

    public void setName(String name) {   // setter
        this.name = name;
    }
}

Person p = new Person();
p.setName("Marcus");
System.out.println(p.getName());  // Marcus
```

Namnkonventionen är `getX()` och `setX(...)`. För en `boolean` heter getter ofta `isX()`. Ramverk som Spring och Jackson letar efter just de namnen, så avvik inte i onödan.

Det är ordigt, och en felstavning i metodnamnet ger ett kompileringsfel först när någon försöker anropa den. Många IDE:er genererar getters och setters åt dig. Språk som C# löste det med properties, i Java skriver vi metoderna själva.

## Bara läsa utifrån

Utelämna settern, och gör gärna fältet `final`. Då kan bara konstruktorn sätta värdet.

```java
static class Product {
    private String name;
    private final double price;          // final: bara getter, ingen setter
    private int count;

    Product(String name, double price) {
        this.name = name;
        this.price = price;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public int getCount() { return count; }

    public void setCount(int count) {
        System.out.println("Antal ändras: " + this.count + " → " + count);
        this.count = count;
    }
}

Product p = new Product("Kaffebryggare", 499.0);
p.setCount(10);
System.out.println(p.getName() + " " + p.getPrice());
```

### Utskrift

```
Antal ändras: 0 → 10
Kaffebryggare 499.0
```

## Validering i settern

Här lönar sig metoderna: du kan kontrollera värdet innan det sparas.

```java
public class BankAccount {
    private double balance;

    public double getBalance() { return balance; }

    public void setBalance(double balance) {
        if (balance < 0) {
            throw new IllegalArgumentException("Saldo kan inte vara negativt");
        }
        this.balance = balance;
    }
}
```

`acc.setBalance(-5)` ger `IllegalArgumentException: Saldo kan inte vara negativt`.

Samma sak gäller att rensa värden. Här trimmas namnet och `null` stoppas:

```java
public void setName(String name) {
    this.name = Objects.requireNonNull(name, "name").trim();
}
// setName("  Anna  ") sparar "Anna"
```

## Beräknad "property"

När värdet kan räknas ut behövs inget fält. Skriv bara en getter.

```java
public class Rectangle {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    // Beräknat värde — inget fält, bara en getter
    public double getArea() { return width * height; }
    public double getPerimeter() { return 2 * (width + height); }
}

Rectangle r = new Rectangle(5, 3);
System.out.println(r.getArea());       // 15.0
System.out.println(r.getPerimeter());  // 16.0
```

## Records — getters utan att skriva dem

För data som bara sätts vid skapandet är en `record` kortast. Kompilatorn skapar privata `final`-fält, konstruktor och läsmetoder. Läsmetoderna heter som komponenten, utan `get`:

```java
record Address(String street, String city, String country) {
    Address {
        if (country == null) country = "Sverige";   // standardvärde i kompakta konstruktorn
    }
}

Address a = new Address("Storgatan 1", "Göteborg", null);
System.out.println(a.street() + ", " + a.city() + ", " + a.country());
System.out.println(a);
```

### Utskrift

```
Storgatan 1, Göteborg, Sverige
Address[street=Storgatan 1, city=Göteborg, country=Sverige]
```

Det finns ingen setter. Vill du ändra något skapar du en ny record. Se [Record i Java](../data-structures/records.md) för mer.

## final-fält vs record

| | Privat fält + getter | `final`-fält + getter | `record` |
|-|-----------------------|------------------------|----------|
| Sätts i konstruktor | ✓ | ✓ | ✓ (automatiskt) |
| Ändras efter skapande | ✓ via setter | ✗ | ✗ |
| Kan ha validering | I konstruktor och setter | I konstruktor | I kompakt konstruktor |
| Läsmetod | `getX()` | `getX()` | `x()` |

Många varianter, eller hur? Börja med privata fält och getters, och lägg till en setter först när du faktiskt behöver ändra något utifrån.

## TL;DR

| Variant | Syntax | När |
|---------|--------|-----|
| Läs och skriv | `getX()` + `setX(...)` | Standard när värdet ska kunna ändras |
| Bara läsa | `final`-fält + `getX()` | Sätts i konstruktorn, sedan oföränderligt |
| Beräknad | `double getArea() { return ...; }` | Värdet räknas ut |
| Validering | `if (...) throw ...` i settern | Skydda objektet från ogiltiga värden |
| Record | `record Address(String street)` | Oföränderlig data, läsmetoden heter `street()` |
