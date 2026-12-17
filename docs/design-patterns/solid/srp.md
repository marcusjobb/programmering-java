---
title: "SRP — vem ringer?"
description: "Single Responsibility Principle handlar inte om att en klass ska göra en sak. Frågan är vem som ringer när koden måste ändras."
parent: SOLID
nav_order: 10
---

# SRP — vem ringer?

## När du läst detta ska du kunna

- Förklara varför "en klass ska göra en sak" är en dålig definition av SRP
- Hitta de aktörer som har skäl att ändra en metod
- Dela upp en klass efter aktör, och avgöra när uppdelningen går för långt

## Tomtens verkstad

Det är december och tomtens verkstad är på gränsen till sammanbrott. Beställningarna rasar in, nissarna skriver etiketter för hand och släden är redan överlastad. Tomten har satt dig på uppgiften: *"Gör ordersystemet rent innan julafton."* Så här ser det ut när det kommer till dig:

**`GiftOrderProcessor.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class GiftOrderProcessor {
    public static final List<String> ORDERS = new ArrayList<>();

    public void process(String child, String gift, int weightKg) {
        // Släd-chefen: får släden plats?
        if (weightKg > 20) {
            throw new IllegalStateException("För tungt för släden");
        }

        // Tomtemor: bokföring
        ORDERS.add(child + ": " + gift + " (" + weightKg + " kg)");

        // Nissarna: etiketten
        System.out.println("*** TILL " + child.toUpperCase() + " ***");
        System.out.println("Innehåll: " + gift);
    }
}
```

Metoden fungerar. Kör vi `new GiftOrderProcessor().process("Kalle", "Tåg", 3)` blir utskriften:

```text
*** TILL KALLE ***
Innehåll: Tåg
```

Men metoden har tre skäl att ändras, och alla tre har ett ansikte.

## "En sak" är fel fråga

Den vanligaste förklaringen av SRP är "en klass ska göra en sak". Den är nästan oanvändbar. Att packa ett paket är en sak. Att skriva en etikett är en sak. Att räkna kilon är också en sak.

Robert C. Martin har själv skärpt formuleringen. I *Clean Architecture* (2017) står det: *"A module should be responsible to one, and only one, actor."* En **aktör** är en person eller grupp som kan be om en ändring. Fråga därför inte vad klassen gör. Fråga **vem som ringer när den måste ändras.**

| Del av metoden | Aktör | Typisk ändring |
|---|---|---|
| Viktgränsen | Släd-chefen | "Nya släden tål 25 kg" |
| `ORDERS.add` | Tomtemor (registret) | "Vi ska spara i en databas" |
| `System.out.println` | Nissarna (paketeringen) | "Etiketten ska ha en gran på" |

Tre aktörer i en metod. När nissarna vill ha en gran på etiketten måste någon öppna samma metod som bestämmer vad släden tål. Så lyckas man en fredag eftermiddag ändra viktgränsen när man egentligen skulle ändra en etikett.

Det finns också ett praktiskt problem: hur testar du viktgränsen? Du kan inte köra `process` utan att skriva till konsolen och till en statisk lista som alla tester delar.

## Uppdelningen

Varje aktör får en egen typ, och en fjärde samordnar. Först det som är data:

**`GiftType.java`**

```java
public enum GiftType { DOLL, TRAIN, BOOK, ROCKET }
```

**`Gift.java`**

```java
public record Gift(String child, GiftType type, int weightKg) { }
```

Släd-chefens regel får en egen klass:

**`SleighRules.java`**

```java
public final class SleighRules {
    public static final int MAX_GIFT_WEIGHT_KG = 20;

    public void ensureFits(Gift gift) {
        if (gift.weightKg() > MAX_GIFT_WEIGHT_KG) {
            throw new IllegalStateException(gift.type() + " väger för mycket för släden.");
        }
    }
}
```

Registret och etiketten blir interfaces, eftersom det är dem Tomtemor och nissarna vill byta ut:

**`OrderRegister.java`**

```java
public interface OrderRegister {
    void add(Gift gift);
}
```

**`LabelPrinter.java`**

```java
public interface LabelPrinter {
    void print(Gift gift);
}
```

Och till sist flödet, som bara samordnar:

**`GiftOrderService.java`**

```java
public final class GiftOrderService {
    private final SleighRules sleighRules;
    private final OrderRegister register;
    private final LabelPrinter printer;

    public GiftOrderService(SleighRules sleighRules, OrderRegister register, LabelPrinter printer) {
        this.sleighRules = sleighRules;
        this.register = register;
        this.printer = printer;
    }

    public void process(Gift gift) {
        sleighRules.ensureFits(gift);
        register.add(gift);
        printer.print(gift);
    }
}
```

`GiftOrderService` har också en aktör: den som äger *ordningen*. Det ändras bara om själva flödet ändras, till exempel "skicka även ett meddelande till Tomtemor".

## Vinsten: nu går det att testa

Två små klasser i testmappen samlar det de får i en lista:

**`FakeRegister.java`**

```java
import java.util.ArrayList;
import java.util.List;

public final class FakeRegister implements OrderRegister {
    public final List<Gift> added = new ArrayList<>();

    @Override
    public void add(Gift gift) {
        added.add(gift);
    }
}
```

**`FakePrinter.java`**

```java
import java.util.ArrayList;
import java.util.List;

public final class FakePrinter implements LabelPrinter {
    public final List<Gift> printed = new ArrayList<>();

    @Override
    public void print(Gift gift) {
        printed.add(gift);
    }
}
```

Nu kan viktgränsen provas utan konsol och utan en delad lista:

```java
@Test
void process_tooHeavyGift_isNeitherRegisteredNorLabelled() {
    var register = new FakeRegister();
    var printer = new FakePrinter();
    var service = new GiftOrderService(new SleighRules(), register, printer);

    assertThrows(IllegalStateException.class,
            () -> service.process(new Gift("Kalle", GiftType.TRAIN, 25)));

    assertTrue(register.added.isEmpty());
    assertTrue(printer.printed.isEmpty());
}
```

Testet ligger i en klass med `import static org.junit.jupiter.api.Assertions.*`-metoderna. Vill du hellre ha en färdig mock än en egen fake kan du använda Mockito, men här är en handskriven fake både kortare och tydligare.

Att `GiftOrderService` får sina beroenden utifrån är nästa princip, [dependency inversion](isp-dip.md#dip-bero-på-abstraktioner).

## SRP kan överdrivas

Den som delar upp allt får klasser med tre rader och ett flöde som bara går att följa med en debugger: `WeightChecker`, `LabelTextBuilder`, `OrderRegisterAdder`. Tumregel: dela när **två olika aktörer** har skäl att ändra samma kod, inte innan. En klass med tre metoder för *samma* aktör är oftast bra som den är.

Klassen som aldrig slutar växa har ett namn, God Object. Se [Antipatterns](../anti-patterns.md#god-object-god-class).

## Prova själv

Ta en klass du känner igen, från jobbet eller ett eget projekt. Lista dess publika metoder, och skriv för varje metod vem som skulle ringa om den måste ändras. Hittar du fler än en aktör finns det en uppdelning att fundera på.

Tomten kommer med fyra önskemål. Vilken klass ändrar du för vart och ett?

1. Släden tål 25 kg.
2. Beställningarna ska sparas i en fil i stället för i minnet.
3. Etiketten ska skrivas på engelska för barn utomlands.
4. Du ska logga varje order till Tomtemor *också* vid fel.

<details>
<summary>Lösningsförslag</summary>

1. `SleighRules`. Ändra konstanten. Ingen annan klass berörs.
2. Ny klass som implementerar `OrderRegister`. `GiftOrderService` ändras inte.
3. En ny `LabelPrinter`, till exempel `EnglishLabelPrinter`. Vilken som används bestäms där `GiftOrderService` skapas.
4. `GiftOrderService`. Det är flödet som ändras, och flödet är dess ansvar. Att ingen av de andra tre klasserna rörs är ett bra tecken.

Har du löst det annorlunda och kan motivera det, så har du inte gjort fel.

</details>

## TL;DR

SRP säger inte "en klass, en sak". Den säger: en modul ska svara inför en aktör, alltså en person eller grupp som kan be om en ändring. Hittar du tre aktörer i en metod, dela efter aktör. Dela inte längre än så.
