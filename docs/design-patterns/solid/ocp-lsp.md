---
title: "OCP och LSP — när en regel ljuger"
description: "Open/Closed: lägg till beteende utan att öppna kod som redan fungerar. Liskov: en subtyp måste hålla bastypens löften, inte bara dess signatur."
parent: SOLID
nav_order: 20
---

# OCP och LSP — när en regel ljuger

## När du läst detta ska du kunna

- Byta en växande `switch` mot regler som kan läggas till utan att något gammalt öppnas
- Förklara skillnaden mellan en typs signatur och dess kontrakt
- Skriva ett kontraktstest som körs mot alla implementationer
- Avgöra när en abstraktion kommer för tidigt

## OCP: öppen för utökning, stängd för ändring

Tomtens verkstad har många nya leksaker, och inslagningen kostar olika mycket beroende på vad gåvan är. `Gift` och `GiftType` är samma typer som på [SRP-sidan](srp.md):

**`WrappingCostSwitch.java`**

```java
public final class WrappingCostSwitch {
    private WrappingCostSwitch() { }

    public static int wrappingCost(Gift gift) {
        return switch (gift.type()) {
            case DOLL -> 5;
            case TRAIN -> 12;
            case BOOK -> 3;
            default -> throw new IllegalStateException("Ingen inslagningsregel för " + gift.type() + ".");
        };
    }
}
```

Det fungerar, tills tomten säger: *"Vi ska börja göra raketer. De kräver särskild inslagning."* Då måste någon öppna `wrappingCost`, som redan är testad, och ändra den. Varje ny leksak är en ny chans att råka förstöra de gamla.

Open/Closed Principle (Bertrand Meyer, 1988) säger att du ska kunna **lägga till** beteende utan att **öppna** kod som redan fungerar. Tricket är att lägga det som varierar bakom en abstraktion.

Här skiljer sig Java en smula från vad du kanske väntar dig. Tar du bort raden med `default` kompilerar inte switchen längre så fort `ROCKET` finns i enumen (kompilatorn säger *the switch expression does not cover all possible input values*). Det är en bra egenskap, för kompilatorn pekar ut varje `switch` som måste uppdateras. Men det är fortfarande en lista av ställen du måste öppna, och det är den listan OCP vill bli av med.

### Reglerna som egna klasser

Varje inslagningsregel svarar på två frågor: gäller jag för den här gåvan, och vad kostar det?

**`WrappingRule.java`**

```java
public interface WrappingRule {
    boolean appliesTo(Gift gift);
    int cost(Gift gift);
}
```

**`DollRule.java`**

```java
public final class DollRule implements WrappingRule {
    @Override public boolean appliesTo(Gift gift) { return gift.type() == GiftType.DOLL; }
    @Override public int cost(Gift gift) { return 5; }
}
```

`TrainRule` och `BookRule` ser likadana ut, med 12 respektive 3 kronor. Beräknaren vet inte längre vilka regler som finns:

**`WrappingCalculator.java`**

```java
import java.util.List;

public final class WrappingCalculator {
    private final List<WrappingRule> rules;

    public WrappingCalculator(List<WrappingRule> rules) {
        this.rules = rules;
    }

    public int costFor(Gift gift) {
        return rules.stream()
                .filter(rule -> rule.appliesTo(gift))
                .findFirst()
                .map(rule -> rule.cost(gift))
                .orElseThrow(() -> new IllegalStateException("Ingen inslagningsregel för " + gift.type() + "."));
    }
}
```

Och nu raketerna:

**`RocketRule.java`**

```java
public final class RocketRule implements WrappingRule {
    @Override public boolean appliesTo(Gift gift) { return gift.type() == GiftType.ROCKET; }
    @Override public int cost(Gift gift) { return 25 + gift.weightKg(); }
}
```

En ny klass, och en rad där reglerna sätts ihop. `WrappingCalculator` och de gamla reglerna är orörda. Det är OCP.

Lägg märke till att något ändå ändras: `GiftType.ROCKET` måste finnas i enumen. OCP betyder inte att *ingenting* ändras. Det betyder att det som redan räknar rätt inte öppnas.

```java
@ParameterizedTest
@CsvSource({"DOLL, 1, 5", "TRAIN, 4, 12", "BOOK, 1, 3", "ROCKET, 10, 35"})
void costFor_knownGift_usesItsRule(GiftType type, int weight, int expected) {
    assertEquals(expected, calculator().costFor(new Gift("X", type, weight)));
}
```

Här är `calculator()` en hjälpmetod i testklassen som skapar en `WrappingCalculator` med de fyra reglerna: `new WrappingCalculator(List.of(new DollRule(), new TrainRule(), new BookRule(), new RocketRule()))`. `@ParameterizedTest` hör till JUnit 5 och gör om texten `"DOLL"` till enumvärdet åt dig.

Mönstret har ett namn: [Strategy](../gof/behavioral/strategy.md). Ett beteende som varierar läggs bakom ett interface, och den som använder det väljer implementation.

## LSP: kontraktet är mer än signaturen

Liskov Substitution Principle (Barbara Liskov, 1987) säger att där koden förväntar sig en bastyp ska vilken subtyp som helst fungera, utan överraskningar. Det räcker inte att koden kompilerar. Kompilatorn kontrollerar redan namn och parametrar. Principen handlar om **beteende**: subtypen måste hålla löftena som basen ger.

### Presentkortet som inte väger något

Släden vill veta vad allt väger:

**`Present.java`**

```java
public interface Present {
    String name();
    int weightKg();
}
```

**`Toy.java`**

```java
public record Toy(String name, int weightKg) implements Present { }
```

Ett `record` skapar metoderna `name()` och `weightKg()` åt dig, och de räknas som implementationer av interfacet.

**`Sleigh.java`**

```java
import java.util.List;

public final class Sleigh {
    private Sleigh() { }

    public static int totalWeight(List<? extends Present> presents) {
        return presents.stream().mapToInt(Present::weightKg).sum();
    }
}
```

Så kommer en nisse med en idé: *"Vi ger bort presentkort också!"* Ett presentkort har ingen vikt, och nissen skriver:

**`GiftCard.java`**

```java
public record GiftCard(String name) implements Present {
    @Override
    public int weightKg() {
        throw new UnsupportedOperationException("Ett presentkort väger inget.");
    }
}
```

Det kompilerar. Men `Sleigh.totalWeight` kraschar med `UnsupportedOperationException` så fort ett presentkort ligger i listan, och släden kan inte lastas. Subtypen bröt löftet "jag har alltid en vikt". Typsystemet kunde inte se det, eftersom löftet aldrig skrevs ner.

### Två sätt att laga det

**A. Håll kontraktet.** Ett kort väger noll:

```java
@Override
public int weightKg() {
    return 0;
}
```

**B. Ändra kontraktet.** Dela upp i `Present` (har ett namn) och `Weighable` (har en vikt). `totalWeight` tar bara emot det som väger något.

A är enklare och räcker när noll är ett ärligt svar. B är ärligare när det inte finns något rimligt värde. Det här är samma sak som [ISP](isp-dip.md#isp-ingen-ska-tvingas-bero-på-det-den-inte-använder): dela interfacet efter vad användaren behöver.

### Kontraktstestet

Löftet kan göras körbart. Ett kontraktstest körs mot *alla* implementationer:

```java
static Stream<Present> presents() {
    return Stream.of(new Toy("Docka", 1), new GiftCard("Presentkort"));
}

@ParameterizedTest
@MethodSource("presents")
void weightKg_neverThrowsAndIsNotNegative(Present present) {
    assertTrue(present.weightKg() >= 0);
}
```

Med lösning A är testet grönt. Med den första versionen av `GiftCard` kastar `weightKg()` och testet går rött för presentkortet:

```text
PresentContractTest.weightKg_neverThrowsAndIsNotNegative:17 » UnsupportedOperation Ett presentkort väger inget.
```

När någon lägger till en tredje sorts present körs samma test mot den. Det är LSP som ett test. Samma idé används för lagring i [kontraktstester för repositories](../repository-contract-tests.md).

### Ett LSP-brott i Java

Du behöver inte leta efter exempel i egen kod. `List.of(...)` ger en lista som inte går att ändra, men typen är fortfarande en `Collection`, och `Collection` har `add`:

```java
import java.util.Collection;
import java.util.List;

public class ReadOnlyDemo {
    public static void main(String[] args) {
        Collection<Integer> numbers = List.of(1, 2);
        numbers.add(3);   // UnsupportedOperationException
    }
}
```

```text
Exception in thread "main" java.lang.UnsupportedOperationException
	at java.base/java.util.ImmutableCollections.uoe(ImmutableCollections.java:142)
```

Kod som tar emot en `Collection<T>` och lägger till något fungerar med en `ArrayList<T>` men kraschar här. Java har i själva verket byggt in undantaget i kontraktet: dokumentationen för `Collection.add` säger att metoden får kasta `UnsupportedOperationException`. Det är ett ärligt sätt att skriva ner ett obekvämt löfte, men den som anropar måste fortfarande veta vilken sort samling den fått. Standardbiblioteket har inget eget skrivskyddat interface som `IReadOnlyCollection` i C#. Ta därför emot `Iterable<T>` eller `Collection<T>` när du bara ska läsa, och skriv i javadoc att du inte ändrar. Se även [Records](../../data-structures/records.md) för typer som av sig själva inte går att ändra.

## OCP kan också överdrivas

Varje abstraktion är en gissning om vad som kommer att ändras. Gissar du rätt slipper du öppna gammal kod. Gissar du fel har du byggt en struktur som ingen behöver och som alla måste förstå. En tumregel många team använder: **abstrahera när du ser den tredje varianten**, inte vid den första. Tomten hade tre leksakstyper och en fjärde på väg. Då var det dags.

## Prova själv

Skriv ett kontraktstest som säger att `cost` aldrig är negativ, för varje regel i `WrappingCalculator`. Vilka krav måste du ställa på `Gift` för att testet ska vara rättvist?

<details>
<summary>Lösningsförslag</summary>

`RocketRule` räknar `25 + vikt`, så en negativ vikt ger fel av en annan orsak än regeln. Kravet är alltså att vikten inte är negativ. Det visar att ett kontrakt ofta beror på vilka värden du släpper *in*. Du kan skärpa `Gift` så att den vägrar negativ vikt, och då slipper varje regel försvara sig själv. I ett `record` görs det i en *kompakt konstruktor*.

</details>

## TL;DR

OCP: lägg det som varierar bakom ett interface, så att nytt beteende betyder en ny klass och inte en ändrad `switch`. LSP: en subtyp måste hålla bastypens löften. Det som inte står i signaturen skriver du som ett kontraktstest. Abstrahera vid den tredje varianten, inte den första.
