---
title: Bra tester och testtäckning
description: "Testtäckning mäter vad som kördes, inte vad som kontrollerades. Här lär du dig skilja ett test som håller från ett som bara ser ut att göra det, och hur du hittar hålen med mutationer."
parent: Testa din kod
nav_order: 35
---

# Bra tester och testtäckning

Ett test som aldrig kan bli rött är värre än inget test alls, för det ger en falsk trygghet. Den här sidan handlar om hur du ser skillnad på ett test som håller och ett som bara ser ut att göra det.

Exemplet är en kundvagn i webbshopen för begagnade gummiankor. Reglerna: högst 5 av samma anka, och totalsumman är pris gånger antal.

## När du läst detta ska du kunna

- Förklara vad testtäckning mäter, och vad den inte mäter.
- Skriva ett test som kontrollerar ett beteende i stället för en implementation.
- Hitta hål i dina tester genom att ändra koden med flit.
- Använda testpyramiden för att avgöra var testerna ska ligga.

## TL;DR

- Testtäckning visar vad som **kördes**, inte vad som **kontrollerades**.
- Ett beteende per test. Testa gränserna.
- Testa beteende, inte implementation.
- Fråga: *"vilket test hade upptäckt om jag ändrade den här raden?"*

---

## Koden

```java
package shop;

import java.math.BigDecimal;

public record Product(String name, BigDecimal price, int weightGrams) {
}
```

```java
package shop;

public record CartItem(Product product, int quantity) {
}
```

```java
package shop;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Cart {

    private static final int MAX_PER_PRODUCT = 5;

    private final List<CartItem> items = new ArrayList<>();

    public List<CartItem> items() {
        return Collections.unmodifiableList(items);
    }

    public BigDecimal subtotal() {
        return items.stream()
            .map(i -> i.product().price().multiply(BigDecimal.valueOf(i.quantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public void add(Product product) {
        add(product, 1);
    }

    public void add(Product product, int quantity) {
        if (quantity < 1) {
            throw new IllegalArgumentException("Antalet måste vara minst 1, men var " + quantity + ".");
        }

        int index = indexOf(product);
        int newQuantity = (index >= 0 ? items.get(index).quantity() : 0) + quantity;

        if (newQuantity > MAX_PER_PRODUCT) {
            throw new IllegalStateException("Högst " + MAX_PER_PRODUCT + " av samma produkt.");
        }

        if (index >= 0) {
            items.set(index, new CartItem(product, newQuantity));
        } else {
            items.add(new CartItem(product, newQuantity));
        }
    }

    public void remove(Product product) {
        items.removeIf(i -> i.product().equals(product));
    }

    private int indexOf(Product product) {
        for (int i = 0; i < items.size(); i++) {
            if (items.get(i).product().equals(product)) {
                return i;
            }
        }
        return -1;
    }
}
```

Och sortimentet vi testar mot. Att samla testdata på ett ställe är en vana värd att skaffa. Då behöver inte varje test uppfinna sin egen anka, och när ett pris ändras ändrar du på ett ställe. Filen ligger i `src/test/java/shop/`:

```java
package shop;

import java.math.BigDecimal;

final class Ducks {

    static final Product CLASSIC = new Product("Klassisk gul anka", new BigDecimal("49"), 120);
    static final Product GIANT = new Product("Gigantanka (lätt skadad)", new BigDecimal("349"), 1800);

    private Ducks() {
    }
}
```

## Testtäckningens lögn

**Code coverage** (testtäckning) visar hur stor del av koden som kördes när testerna gick. Här är ett enda test. Läs det noga:

```java
@Test
void runsEverythingAndChecksNothing() {
    var cart = new Cart();
    cart.add(Ducks.CLASSIC, 2);
    cart.add(Ducks.CLASSIC);
    cart.add(Ducks.GIANT);
    cart.remove(Ducks.GIANT);
    cart.subtotal();
    try { cart.add(Ducks.CLASSIC, 0); } catch (IllegalArgumentException ignored) { }
    try { cart.add(Ducks.CLASSIC, 9); } catch (IllegalStateException ignored) { }
}
```

Det finns inte en enda `assert`. Det kan aldrig bli rött, om inte koden kraschar på ett oväntat sätt. Kör det med täckning. Verktyget i Java heter **JaCoCo**, och du lägger till det i `<plugins>` i `pom.xml`:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

```bash
mvn test -Dtest=CartRunsEverythingTest
```

Rapporten hamnar i `target/site/jacoco/`. Öppna `index.html` i webbläsaren, eller läs `jacoco.csv`. För klassen `Cart` står det:

```text
INSTRUCTION_MISSED 0, INSTRUCTION_COVERED 127
BRANCH_MISSED 0,      BRANCH_COVERED 12
LINE_MISSED 0,        LINE_COVERED 24
```

100 procent av raderna och 100 procent av grenarna, från ett test som inte kontrollerar något. Täckning mäter **vad som kördes**, inte **vad som kontrollerades**.

Det betyder inte att täckning är värdelös. Den är en karta över det du *aldrig* testat: står en metod på 0 procent vet du att ingen tittar på den. Men en hög siffra är aldrig ett bevis på att koden fungerar.

Det vanligaste misstaget är att jaga siffran. Den vanligaste frågan från den som just börjat jobba är "hur mycket täckning ska vi ha?", och svaret är att siffran är fel fråga. Projekt med 95 procent där ingen vågar ändra något finns. Det finns också projekt med 60 procent där alla sover gott. Skillnaden är om testerna *kontrollerar* något. Det är som att räkna hur många gånger vaktmästaren gick förbi dörren, i stället för om den var låst.

## Ett beteende per test

Ett bra test svarar på en fråga:

```java
@Test
void addSameDuckTwiceMergesIntoOneLine() {
    var cart = new Cart();

    cart.add(Ducks.CLASSIC);
    cart.add(Ducks.CLASSIC);

    assertEquals(1, cart.items().size());
    assertEquals(2, cart.items().get(0).quantity());
}
```

Testet kontrollerar *en sak*: att samma anka slås ihop till en rad. Båda `assertEquals` hör ihop (en rad, med antal två). Blir testet rött vet du direkt vad som är fel.

Tumregel: har testet ordet "And" i namnet, eller flera Act, är det troligen två tester.

## Gränsvärden med `@ParameterizedTest`

Fel bor vid gränsen. Max fem av samma anka, så vi testar fem och sex:

```java
@ParameterizedTest
@ValueSource(ints = {1, 5})
void addQuantityUpToTheLimitIsAllowed(int quantity) {
    var cart = new Cart();

    cart.add(Ducks.CLASSIC, quantity);

    assertEquals(quantity, cart.items().get(0).quantity());
}

@ParameterizedTest
@ValueSource(ints = {6, 9})
void addQuantityAboveTheLimitIsRefused(int quantity) {
    var cart = new Cart();

    assertThrows(IllegalStateException.class, () -> cart.add(Ducks.CLASSIC, quantity));
}
```

Vi delade upp det i två tester i stället för att lägga en `if` inne i ett enda. En `if` i ett test är en doft av problem: testet har fått en egen logik som kan vara fel. Två små tester som var och ett säger en sak läser också bättre i rapporten.

## Testa beteende, inte implementation

Kundvagnen lagrar raderna i en `List<CartItem>`. Byter vi till en `Map<Product, Integer>` ska **inga tester behöva ändras**. Det är måttet på ett bra test: det vet vad kunden vill, inte hur koden gör.

Ett test som blir rött när du bara flyttat runt inuti koden är ett dåligt test. Det kallas ett *skört* test (brittle), och det är vad som får team att sluta lita på sina tester.

## Mutationer: överlever testerna om koden går sönder?

Här är ett bättre mått än täckning, och du kan göra det för hand. Ändra koden *med flit* och se om något test blir rött. Gör du det systematiskt kallas det **mutationstestning** (mutation testing): verktyg ändrar koden åt dig, till exempel `>` till `>=`, och räknar hur många ändringar som upptäcks. I Java är PIT (pitest) det vanliga verktyget. Vi gör det för hand här, och PIT är inte provkört i den här boken.

Tre mutationer i `Cart`, mot testerna ovan:

| Ändring | Upptäcktes? |
|---|---|
| `newQuantity > MAX_PER_PRODUCT` blir `newQuantity >= MAX_PER_PRODUCT` | Ja, gränsfallet 5 blir rött |
| `.multiply(BigDecimal.valueOf(i.quantity()))` tas bort | Nej, om du inte har ett test som köper fler än en av samma anka |
| `quantity < 1` blir `quantity < 0` | **Nej, alla tester gröna** |

De två sista är *överlevande mutanter*: koden är fel och ingen märker det. Täckningen hade aldrig visat det, för raderna körs ju. Det enda testet som anropar `add` med `0` är `runsEverythingAndChecksNothing`, och det kontrollerar ingenting.

Fixen är ett test per hål:

```java
@Test
void subtotalThreeOfTheSameDuckMultipliesByQuantity() {
    var cart = new Cart();

    cart.add(Ducks.CLASSIC, 3);

    assertEquals(new BigDecimal("147"), cart.subtotal());
}

@Test
void addZeroOfADuckIsRefused() {
    var cart = new Cart();

    assertThrows(IllegalArgumentException.class, () -> cart.add(Ducks.CLASSIC, 0));
}
```

Kör mutationerna igen och båda blir röda. Det här är en bra vana inför varje inlämning: ändra något i koden och fråga *"vilket test hade upptäckt det?"*. Kan du inte svara saknas ett test.

## Testpyramiden

```mermaid
flowchart TB
    A["Webbläsartest<br/>klicka igenom sidan, få"]
    B["Integrationstest<br/>kundvagn + databas, några"]
    C["Enhetstester<br/>Cart, ShippingCalculator, DiscountCalculator, många"]
    A --- B --- C
```

- **Enhetstester** (många): `Cart`, `ShippingCalculator`, `DiscountCalculator`. Millisekunder, inga beroenden.
- **Integrationstester** (några): beställningen sparas faktiskt i en databas.
- **Webbläsartester** (få): någon klickar sig genom sidan till kassan.

Pyramiden finns för att det är billigt att ha rätt i botten. Har du lagt logiken i vanliga klasser, som här, kan de flesta testerna vara snabba. Hade räknandet legat i en sidkomponent skulle varje test kräva en webbläsare.

## Fyra frågor till ett test

1. Kan jag läsa det? Namnet och Arrange–Act–Assert berättar vad som testas.
2. Går det sönder av rätt skäl? Inte för att ett annat test körts före.
3. Testar det beteende, inte implementation?
4. **Hade det upptäckt att koden är fel?** Det är mutationsfrågan.

## Prova själv

1. 🟢 Ta ett eget projekt med tester. Ändra ett `>` till `>=` någonstans i koden och kör testerna. Blev något rött?
2. 🟡 Lägg till JaCoCo, kör `mvn test` och leta upp en metod på 0 procent i rapporten. Skriv ett test för den, med en `assert`.
3. 🔴 Skriv ett test som ger 100 procent täckning av en metod men ändå missar en bugg.

## Vidare

- [Enhetstester från grunden](unit-tests.md)
- [Vad kan gå fel?](edge-cases.md)
- [Testtäckning](code-coverage.md): JaCoCo och rapporten på djupet.
