---
title: "Composition root — vem sätter ihop allt?"
description: "Någon måste skriva new. Composition root är det enda stället där objektgrafen sätts ihop, för hand eller med en DI-container."
parent: Designmönster
nav_order: 26
---

# Composition root — vem sätter ihop allt?

## När du läst detta ska du kunna

- Peka ut var ett program sätter ihop sina objekt
- Sätta ihop en objektgraf för hand ("pure DI") och med en container
- Förklara varför reglernas ordning aldrig ska gömmas i registreringsordningen

## Någon måste skriva `new`

När en klass får sina beroenden i konstruktorn skapar den inte längre sina egna. Det är dependency injection. Men någon måste fortfarande skriva `new`. Frågan är bara var.

Svaret är **composition root**: ett enda ställe, så nära programmets start som möjligt, där alla objekt skapas och kopplas ihop. I ett vanligt Java-program är det `main`. I en webbapp ([Spring Boot](../web/index.md), som kommer senare i boken) är det den klass och konfiguration som startar appen. Resten av koden skriver aldrig `new` för sina beroenden.

Skillnaden mellan princip, teknik och verktyg är värd att hålla isär:

| | Vad | Nivå |
|---|---|---|
| Dependency Inversion | Bero på abstraktioner | En designprincip |
| Dependency Injection | Ge en klass dess beroenden utifrån | En teknik |
| DI-container | Ett bibliotek som skapar objekten åt dig | Ett verktyg |

Du kan följa principen utan container. Du kan använda en container och ändå bryta mot principen, till exempel genom att skicka runt containern och be den om saker överallt. Principen finns på [Repository och Dependency Inversion](repository-dependency-inversion.md) och på [SOLID: ISP och DIP](solid/isp-dip.md).

## Exemplet: en order med två rabatter

Typerna är små. Rabatterna delar ett interface. Pengar räknas i hela kronor, så att exemplet blir kort (en riktig butik använder `BigDecimal`):

**`PriceRule.java`**

```java
public interface PriceRule {
    int apply(int total);
}
```

**`PercentDiscountRule.java`**

```java
public record PercentDiscountRule(int percent) implements PriceRule {
    @Override
    public int apply(int total) {
        return total * (100 - percent) / 100;
    }
}
```

**`FixedDiscountRule.java`**

```java
public record FixedDiscountRule(int amount) implements PriceRule {
    @Override
    public int apply(int total) {
        return total - amount;
    }
}
```

Räknaren kör reglerna i den ordning de kommer in:

**`PriceCalculator.java`**

```java
import java.util.List;

public final class PriceCalculator {
    private final List<PriceRule> rules;

    public PriceCalculator(List<PriceRule> rules) {
        this.rules = rules;
    }

    // Reglerna körs i den ordning de kommer in. Ordningen är affärslogik.
    public int calculate(int total) {
        int sum = total;
        for (PriceRule rule : rules) {
            sum = rule.apply(sum);
        }
        return sum;
    }
}
```

Och en tjänst som tar emot en order, med ett register bakom ett interface:

**`OrderRegister.java`**

```java
public interface OrderRegister {
    void add(String order);
}
```

**`InMemoryOrderRegister.java`**

```java
import java.util.ArrayList;
import java.util.List;

public final class InMemoryOrderRegister implements OrderRegister {
    private final List<String> orders = new ArrayList<>();

    @Override
    public void add(String order) {
        orders.add(order);
    }

    public List<String> orders() {
        return List.copyOf(orders);
    }
}
```

**`OrderService.java`**

```java
public final class OrderService {
    private final PriceCalculator calculator;
    private final OrderRegister register;

    public OrderService(PriceCalculator calculator, OrderRegister register) {
        this.calculator = calculator;
        this.register = register;
    }

    public int place(String customer, int total) {
        int price = calculator.calculate(total);
        register.add(customer + ": " + price);
        return price;
    }
}
```

## Pure DI: för hand

`main` är composition root:

```java
var register = new InMemoryOrderRegister();
var calculator = new PriceCalculator(List.of(new PercentDiscountRule(10), new FixedDiscountRule(150)));
var service = new OrderService(calculator, register);
System.out.println("Pure DI: " + service.place("Kalle", 1000));   // Pure DI: 750
```

Det kallas ibland *pure DI*. Ingen magi, och kompilatorn säger till om något saknas. För ett litet program är det helt okej.

## Med en container

När grafen växer blir handskriven ihopsättning jobbig. Då hjälper en container: du berättar vilka typer som finns och hur de byggs, och containern bygger dem när någon ber om dem. De stora i Java-världen (Spring, Guice, Jakarta CDI) läser konstruktorerna åt dig, så att du slipper skriva `new` alls. De finns inte med i boken än (Spring kommer senare), och jag har därför inte kört något exempel med dem. Det här är ett ärligt sätt att se vad en container i grunden är: en tabell över hur varje typ byggs, och en minnesplats för det som redan är byggt.

**`Container.java`**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Supplier;

// En minimal container: vet hur varje typ byggs, och bygger den första gången någon ber om den.
public final class Container {
    private final Map<Class<?>, Supplier<?>> recipes = new HashMap<>();
    private final Map<Class<?>, Object> instances = new HashMap<>();

    public <T> void register(Class<T> type, Supplier<? extends T> recipe) {
        recipes.put(type, recipe);
    }

    public <T> T get(Class<T> type) {
        Object instance = instances.get(type);
        if (instance == null) {
            Supplier<?> recipe = recipes.get(type);
            if (recipe == null) {
                throw new IllegalStateException("Ingen registrering för " + type.getSimpleName());
            }
            instance = recipe.get();
            instances.put(type, instance);
        }
        return type.cast(instance);
    }
}
```

Och så används den i `main`:

```java
var container = new Container();
container.register(PriceCalculator.class,
        () -> new PriceCalculator(List.of(new PercentDiscountRule(10), new FixedDiscountRule(150))));
container.register(OrderRegister.class, InMemoryOrderRegister::new);
container.register(OrderService.class,
        () -> new OrderService(container.get(PriceCalculator.class), container.get(OrderRegister.class)));
System.out.println("Container: " + container.get(OrderService.class).place("Pelle", 1000));   // Container: 750
```

`container.get(OrderService.class)` ersätter `new OrderService(...)`. Containern ser att receptet vill ha en `PriceCalculator` och ett `OrderRegister`, bygger dem, och skickar in dem. Vi skrev recepten själva. Skillnaden mot en riktig container är att den hade hittat dem genom att läsa konstruktorerna. Samma sak varje gång: `get` ger tillbaka *samma* instans nästa gång, vilket är en singleton-livstid. Vilka livstider som finns och vad som går fel när de blandas står på [Livstider och captive dependency](di-lifetimes.md).

## Fällan: ordningen är affärslogik

En lista av regler körs i den ordning den är skriven. Det är bekvämt, och farligt, för reglernas ordning ändrar priset:

```java
var swapped = new PriceCalculator(List.of(new FixedDiscountRule(150), new PercentDiscountRule(10)));
System.out.println("Omkastad ordning: " + swapped.calculate(1000));   // Omkastad ordning: 765
```

Tio procent av 1 000 och sedan 150 kr av ger 750. 150 kr av och sedan tio procent ger 765. En kollega som sorterar raderna i bokstavsordning "för att det ser snyggare ut" har just ändrat priserna.

I en container med många registreringar av samma interface blir frågan *vilken ordning listan får*. Hur Spring och de andra avgör det måste du slå upp i deras dokumentation när du kommer dit (ej kontrollerat här). Det finns två vanliga sätt att hantera det oavsett verktyg. Antingen skapar du räknaren för hand i composition root, så att ordningen står synlig på ett ställe. Eller så låter du varje regel ha en uttrycklig ordning (en metod eller ett fält) som räknaren sorterar på. Gör aldrig affärsbeslut beroende på radordningen i en registreringsfil.

## Prova själv

Lägg till en tredje regel, `new PercentDiscountRule(5)`, sist i listan. Vad blir priset på 1 000 kr? Räkna först för hand, kör sedan. Stämmer det? Titta på vilken typ vi räknar med.

<details>
<summary>Lösningsförslag</summary>

Efter 10 procent och 150 kr är vi på 750. Fem procent av 750 är 37,5, så svaret borde bli 712,5. Programmet skriver `712`: vi räknar med `int`, och heltalsdivisionen kapar decimalerna. Det är ett bra exempel på varför pengar i riktig kod hör hemma i `BigDecimal`.

</details>

## TL;DR

Composition root är det enda stället där objekten skapas och kopplas ihop, vanligen `main`. Du kan göra det för hand eller med en container, och principen är densamma. Låt aldrig något viktigt, som ordningen på prisregler, bero på i vilken ordning raderna råkar stå.
