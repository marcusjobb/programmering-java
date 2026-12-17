---
title: toString, equals och hashCode
description: "Alla klasser i Java ärver från Object. Det ger alla objekt en toString()-metod — men standardversionen returnerar bara typnamn och en hashkod. Genom att skriva över den kan du styra hur ditt objekt visas som text."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 70
---
# toString, equals och hashCode

Alla klasser i Java ärver från `Object`. Det ger alla objekt en `toString()`-metod — men standardversionen returnerar bara typnamn och en hashkod. Genom att skriva över den (`@Override`) kan du styra hur ditt objekt visas som text.

## När du läst detta ska du kunna

- Förklara varför alla klasser har `toString()`
- Skriva en `@Override` av `toString()` i en klass
- Förstå att `System.out.println` och strängsammanslagning anropar `toString()` implicit
- Skriva `equals` och `hashCode` som hör ihop
- Förklara när `toString()` är användbart i felsökning

## Standardbeteendet

Utan override returnerar `toString()` klassens namn, ett snabel-a (`@`) och objektets hashkod i hexadecimal form.

```java
static class Car {
    String brand = "Volvo";
    int year = 2020;
}

Car car = new Car();
System.out.println(car);   // Car@1b6d3586  (siffrorna varierar)
```

Inte speciellt informativt. Hashkoden är inte heller samma mellan olika körningar.

## Override av toString

Lägg till `@Override` på `toString()` för att styra utskriften. Annotationen gör att kompilatorn protesterar om du stavar fel på metodnamnet.

```java
public class Car {
    private final String brand;
    private final int year;

    public Car(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    @Override
    public String toString() {
        return brand + " (" + year + ")";
    }
}

Car car = new Car("Volvo", 2020);
System.out.println(car);                          // Volvo (2020)
System.out.println("Bilen: " + car);              // Bilen: Volvo (2020)
System.out.println(String.format("Bilen: %s", car));  // Bilen: Volvo (2020)
```

### Utskrift

```
Volvo (2020)
Bilen: Volvo (2020)
Bilen: Volvo (2020)
```

## Vanliga användningsfall

`toString()` anropas implicit av:
- `System.out.println(Object)`
- Strängsammanslagning med `+`
- `String.format` med `%s`, `String.valueOf` och `StringBuilder.append`
- Debuggern i IntelliJ, Eclipse och VS Code, som visar `toString()` i variabelvyn
- `List.toString()` och `Map.toString()`, som anropar `toString()` på varje element

Det gör `toString()` till ett enkelt och kraftfullt verktyg för felsökning.

## equals och hashCode hör ihop

Två `Car`-objekt med samma innehåll är inte samma sak för Java. Operatorn `==` jämför **referenser**, och standardversionen av `equals` gör också det. Vill du jämföra innehåll skriver du över `equals`, och då **måste** du skriva över `hashCode` också, annars beter sig `HashSet` och `HashMap` konstigt.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Car other)) return false;
    return year == other.year && brand.equals(other.brand);
}

@Override
public int hashCode() {
    return Objects.hash(brand, year);
}
```

Regeln: två objekt som är `equals` ska ha samma `hashCode`. Då hittar en `HashSet` dubbletterna:

```java
Car car  = new Car("Volvo", 2020);
Car same = new Car("Volvo", 2020);
System.out.println(car == same);       // false — olika objekt i minnet
System.out.println(car.equals(same));  // true — samma innehåll

Set<Car> cars = new HashSet<>();
cars.add(car);
cars.add(same);
System.out.println(cars.size());       // 1
```

Utan override av `equals` och `hashCode` hade `cars.size()` blivit 2. Det är samma sak som händer med en klass som aldrig fått dem:

```java
Set<NoEquals> bad = new HashSet<>();
bad.add(new NoEquals("Kalle"));
bad.add(new NoEquals("Kalle"));
System.out.println(bad.size());        // 2
```

Skriver du bara datahållare behöver du inte göra något av detta för hand: en [record](../data-structures/records.md) får `toString`, `equals` och `hashCode` baserade på innehållet automatiskt.

Har du fått `Car@1b6d3586` utskrivet i stället för ett namn? Välkommen i klubben, här är botemedlet.

## TL;DR

- Alla klasser ärver `toString()`, `equals()` och `hashCode()` från `Object`
- Standardversionen av `toString()` ger typnamn och hashkod — inte så användbart
- Skriv `@Override public String toString()` för att styra hur objektet visas
- Anropas automatiskt av `println`, `+` och debuggern
- Skriver du över `equals`, skriv över `hashCode` också
- En `record` gör allt tre åt dig
