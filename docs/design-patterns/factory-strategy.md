---
title: Factory och Strategy
description: "Problemet: kod som anropar new ConcreteClass() direkt är hårt kopplad till den exakta typen. Factory flyttar ut new, Strategy gör en algoritm utbytbar."
parent: Designmönster
nav_order: 10
---

# Factory och Strategy

## När du läst detta ska du kunna

- Förklara varför Factory-mönstret finns
- Skriva en enkel factory-metod
- Förklara Strategy-mönstret och peka ut det i Java du redan använt

## Factory — flytta ut `new`

Problemet: kod som anropar `new ConcreteClass()` direkt är hårt kopplad till den exakta typen. Byter du implementation måste du hitta och ändra varje `new`-anrop.

```java
interface Notifier {
    void send(String message);
}

class EmailNotifier implements Notifier {
    @Override
    public void send(String message) { System.out.println("E-post: " + message); }
}

class SmsNotifier implements Notifier {
    @Override
    public void send(String message) { System.out.println("SMS: " + message); }
}

final class NotifierFactory {
    private NotifierFactory() { }

    static Notifier create(String channel) {
        return switch (channel) {
            case "email" -> new EmailNotifier();
            case "sms" -> new SmsNotifier();
            default -> throw new IllegalArgumentException("Okänd kanal: " + channel);
        };
    }
}
```

```java
Notifier notifier = NotifierFactory.create("email");
notifier.send("Din beställning har skickats.");
```

Anroparen bryr sig bara om `Notifier`. Vilken konkret klass som faktiskt skapas är factoryns beslut, inte anroparens. Lägger du till en `PushNotifier` senare ändrar du bara factoryn, aldrig koden som använder notifiers. När det lönar sig att skriva en factory, och när det är för tidigt, står på [Factory när new sprids](factory-shotgun-surgery.md).

## Strategy — byt algoritm vid körning

Problemet: du behöver flera sätt att göra samma sak (sortera, validera, beräkna pris), och vill kunna byta metod utan `if`/`switch`-kedjor utspridda i koden.

```java
interface DiscountStrategy {
    int calculateDiscount(int price);
}

class NoDiscount implements DiscountStrategy {
    @Override
    public int calculateDiscount(int price) { return 0; }
}

class PercentDiscount implements DiscountStrategy {
    private final int percent;

    PercentDiscount(int percent) { this.percent = percent; }

    @Override
    public int calculateDiscount(int price) { return price * percent / 100; }
}

class Order {
    private final int price;
    private DiscountStrategy discount = new NoDiscount();

    Order(int price) { this.price = price; }

    void setDiscount(DiscountStrategy discount) { this.discount = discount; }

    int finalPrice() { return price - discount.calculateDiscount(price); }
}
```

Priset är heltal kronor för att hålla exemplet litet. Riktiga pengar hör hemma i `BigDecimal`, se [decimal och BigDecimal](../variables/decimal.md).

```java
var order = new Order(1000);
order.setDiscount(new PercentDiscount(20));
System.out.println(order.finalPrice());   // 800
```

Bytet av strategi sker genom att sätta en annan implementation, inte genom att skriva om `Order`.

## Du har redan använt Strategy

Det här mönstret är inbyggt i Java på flera ställen du redan känner till:

```java
List<Integer> numbers = new ArrayList<>(List.of(5, 2, 8, 1));
numbers.sort((a, b) -> b.compareTo(a));   // Strategy: sortera fallande, via en Comparator

var byAge = people.stream().sorted(Comparator.comparing(Person::age)).toList();  // Strategy: sorteringsnyckeln är utbytbar
```

`Comparator<T>` som du skickar till `sort()`, och nyckelfunktionen du skickar till `Comparator.comparing()` i [Streams](../data-structures/linq-streams.md), är strategier: utbytbara algoritmer som injiceras i stället för att hårdkodas. Ett lambda-uttryck är bara ett kort sätt att skriva en `Comparator`.

La du märke till att `if`-kedjan försvann? Vi frågar inte längre vem det är, vi ber dem bara göra sitt jobb.

## TL;DR

Factory flyttar ansvaret för att skapa objekt bort från koden som använder dem, så att du byter implementation på ett ställe. Strategy gör en algoritm utbytbar vid körning. Du har redan använt det varje gång du skickat ett lambda-uttryck till `sort()` eller `Comparator.comparing()`.
