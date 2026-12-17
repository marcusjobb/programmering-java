---
title: "Factory när new sprids"
description: "När kunskapen om hur ett objekt ser ut ligger på flera ställen blir varje ändring en jakt. En factory samlar den på ett ställe, men väntar tills det behövs."
parent: Designmönster
nav_order: 12
---

# Factory när `new` sprids

## När du läst detta ska du kunna

- Känna igen Shotgun Surgery och förklara hur en factory botar den
- Välja mellan `Optional`, `null` och undantag när en factory får en okänd nyckel
- Avgöra när en factory ännu inte behövs

[Factory och Strategy](factory-strategy.md) visar hur en factory ser ut. Den här sidan visar *när* du ska skriva en, och vad den kostar. Först problemet, sedan namnet.

## Tre kunder, tre stavningar

Webbshopen för begagnade gummiankor har rabattkuponger. Kalle skriver `julanka10` med gemener. Pelle skriver `  JulAnka10 ` med mellanslag. Tjalle skriver `FUSKKOD` och hoppas på det bästa. Kassan ska reda ut alltihop utan att krascha.

Kupongen är bara data, så den är ett `record`:

**`Coupon.java`**

```java
import java.time.LocalDate;

public record Coupon(String code, int percent, int minimumOrder, LocalDate expiresOn, boolean freeShipping) {
    // Java har inga valfria argument, så den vanliga kupongen får en egen konstruktor.
    public Coupon(String code, int percent, int minimumOrder, LocalDate expiresOn) {
        this(code, percent, minimumOrder, expiresOn, false);
    }
}
```

Kassan skapar kupongen när kunden skriver in koden:

```java
var coupon = new Coupon("JULANKA10", 10, 200, LocalDate.of(2026, 12, 31));
```

Sedan behöver adminsidan visa samma kupong. Och testet. Och en kampanjsida. Java har inga namngivna argument, så de tre talen står där utan etikett. En vecka senare har någon ändrat minimiordern till 250 kr på ett av ställena:

```java
var checkoutCoupon = new Coupon("JULANKA10", 10, 200, LocalDate.of(2026, 12, 31));
var adminCoupon = new Coupon("JULANKA10", 10, 250, LocalDate.of(2026, 12, 31)); // någon ändrade bara här
```

Samma kupong, två regler, beroende på var kunden klickar. Problemet har ett namn: **Shotgun Surgery**. En ändring kräver att du öppnar tio filer, och du glömmer en. Orsaken är att kunskapen om *hur en kupong ser ut* ligger utspridd i varje `new`.

## Lösningen: ett ställe

Flytta kunskapen till en factory, ett objekt vars jobb är att skapa andra objekt:

**`CouponFactory.java`**

```java
import java.time.LocalDate;
import java.util.Locale;
import java.util.Optional;

// All kunskap om hur en kupong ser ut finns här och ingen annanstans.
public final class CouponFactory {
    public Optional<Coupon> create(String code) {
        return switch (code.trim().toUpperCase(Locale.ROOT)) {
            case "JULANKA10" -> Optional.of(new Coupon("JULANKA10", 10, 200, LocalDate.of(2026, 12, 31)));
            case "ANKA20" -> Optional.of(new Coupon("ANKA20", 20, 500, LocalDate.of(2027, 1, 15)));
            case "GRATISFRAKT" -> Optional.of(new Coupon("GRATISFRAKT", 0, 0, LocalDate.of(2027, 1, 31), true));
            default -> Optional.empty();
        };
    }
}
```

Tre saker att lägga märke till. `trim()` och `toUpperCase(Locale.ROOT)` gör att `  JulAnka10 ` räknas som `JULANKA10` (`Locale.ROOT` ser till att versalerna blir likadana på alla datorer, oavsett språkinställning). Alla `new Coupon(...)` finns på ett ställe. Och en okänd kod ger ett tomt `Optional`, inte ett undantag.

```java
@ParameterizedTest
@ValueSource(strings = {"JULANKA10", "julanka10", "  JulAnka10 "})
void create_knownCode_isCaseAndSpaceInsensitive(String code) {
    var coupon = new CouponFactory().create(code);

    assertTrue(coupon.isPresent());
    assertEquals("JULANKA10", coupon.get().code());
}

@Test
void create_unknownCode_returnsEmpty() {
    assertTrue(new CouponFactory().create("FUSKKOD").isEmpty());
}
```

Kör vi fabriken på de två stavningarna ser vi:

```text
Optional[Coupon[code=JULANKA10, percent=10, minimumOrder=200, expiresOn=2026-12-31, freeShipping=false]]
Optional.empty
```

Det här är den enklaste formen, *Simple Factory*. Den ingår inte bland GoF:s 23 mönster men är första stationen dit, se [Skapande mönster](gof/creational/index.md#innan-gof--simple-factory). [Abstract Factory](gof/creational/abstract-factory.md), som skapar hela familjer av objekt, är sällan det du behöver i vardagen.

## Avvägningar

**`Optional`, `null` eller undantag?** Här är en okänd kod inget fel. Det händer varje dag när kunder skriver fel, så ett svar som kan saknas passar bättre. I Java är `Optional` det vanliga sättet att säga det i typen, och då tvingas den som anropar ta ställning. (Returnerar du i stället `null` måste den som anropar komma ihåg att kontrollera, och kompilatorn hjälper inte till.) I [Factory och Strategy](factory-strategy.md) kastar `NotifierFactory` i stället ett undantag, eftersom en okänd kanal där är ett programmeringsfel och inte en inmatning från en människa. Ett undantag ska göra ljud direkt, i stället för att ge `null` som kraschar tre lager längre ner. Välj efter vem som kan ha gjort felet.

**`switch` som växer.** Med tre kuponger är `switch` rätt. Med trettio hör kupongerna hemma i en tabell eller en konfigurationsfil, och factoryn läser därifrån. Att lägga till utan att öppna det som fungerar är [OCP](solid/ocp-lsp.md#ocp-öppen-för-utökning-stängd-för-ändring) igen.

**Behöver factoryn beroenden?** Skapas kuponger utifrån till exempel dagens datum, ta in en `Clock` i konstruktorn. Factoryn är då en vanlig tjänst som sätts ihop i [composition root](composition-root.md).

**Gör den inte för tidigt.** Har du **ett** `new` på **ett** ställe behöver du ingen factory. Skapas objektet på ett ställe och alltid på samma sätt räcker `new`. Factoryn lönar sig först när skapandet har regler (trimma, versaler, okänd kod) eller sprids över flera platser.

## Prova själv

Lägg till en ny kupong, `VINTER15`, 15 procent, minst 300 kr, giltig till 2027-02-28. Hur många filer behöver du öppna? Skriv testet först.

<details>
<summary>Lösningsförslag</summary>

En: `CouponFactory.java`, plus testfilen. Det är det som är poängen. Utan factory hade du letat upp varje `new Coupon(...)` som gäller kampanjen.

</details>

## TL;DR

En factory samlar kunskapen om hur ett objekt skapas på ett ställe, så att en ändring inte blir en jakt genom tio filer (Shotgun Surgery). Okänd nyckel från en människa: ett tomt `Optional`. Okänd nyckel som är ett programmeringsfel: undantag. Skriv inte factoryn förrän `new` verkligen sprids.
