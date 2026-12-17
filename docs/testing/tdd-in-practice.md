---
title: TDD i praktiken
description: "Testlista, fake it, triangulering och buggen först. Verktyg som gör röd–grön–refaktorera snabbare, och en ärlig lista över när TDD inte lönar sig."
parent: Testa din kod
nav_order: 30
---

# TDD i praktiken

[TDD](tdd.md) handlar om rytmen röd, grön, refaktorera. Här är tre verktyg som gör rytmen snabbare, och en fjärde sak som många missar: att TDD är som bäst när du jagar en bugg.

Exemplet är portot i en webbshop för begagnade gummiankor. Kunden beställer:

> *"Under 500 gram kostar frakten 39 kronor. Upp till 2 kilo 69 kronor. Tyngre än så 129. Och köper man för 500 kronor eller mer är det fri frakt."*

Hade du skrivit koden direkt hade det blivit ett gäng `if`. Vi gör det i stället med testerna först.

## När du läst detta ska du kunna

- Skriva en testlista innan första testet.
- Använda *fake it* och triangulering för att låta testerna dra fram koden.
- Börja med ett rött test när någon rapporterar en bugg.
- Avgöra när TDD inte är rätt verktyg.

## TL;DR

- **Testlista** först: se hela uppgiften och välj nästa test.
- **Fake it** och **triangulering**: fusket får leva tills ett test tvingar bort det.
- **Buggen först**: skriv testet som återskapar buggen innan du fixar den.
- **Ping-pong** i par: en skriver testet, en skriver koden, byt.
- TDD passar inte alltid.

---

## Verktyg 1: testlistan

Innan du skriver ett enda test: skriv en **lista** över vad som ska fungera. På papper eller i en kommentar. Inga detaljer, bara scenarier:

- 100 g, litet köp: 39
- 501 g: 69
- 2 001 g: 129
- köp på 500 kr: 0
- noll gram: kastar

Listan gör tre saker. Du ser hela uppgiften. Du kan välja *nästa* test i stället för det som lockar mest. Och du kan lägga till fall när du kommer på dem under vägen. Du behöver inte skriva alla tester på en gång, utan ett i taget, från listan.

## Verktyg 2: fake it och triangulering

🔴 Första testet från listan:

```java
@Test
void calculateLightParcelCosts39() {
    int cost = new ShippingCalculator().calculate(100, 100);

    assertEquals(39, cost);
}
```

Priserna är hela kronor, så vi använder `int`. Behöver du öre eller procent ska du ta `BigDecimal`, aldrig `double`. Rabattkupongen längre ner gör det.

🟢 Det enklaste som kan fungera:

```java
public int calculate(int weightGrams, int subtotal) {
    return 39;
}
```

Det är fusk. Och det är meningen: *fake it*. Koden får låtsas tills ett test tvingar den att bli på riktigt.

🔴 Nästa test: 501 gram ska kosta 69. Nu räcker inte `return 39`. Det kallas **triangulering**: ett test till tills fusket inte håller, och först då skriver du den riktiga koden.

🟢

```java
public int calculate(int weightGrams, int subtotal) {
    return weightGrams <= 500 ? 39 : 69;
}
```

Och så vidare ner i listan. Varje test tvingar fram en liten bit till. När listan är avklarad ser klassen ut så här:

```java
package shipping;

public class ShippingCalculator {

    private static final int FREE_SHIPPING_FROM = 500;

    public int calculate(int weightGrams, int subtotal) {
        if (weightGrams < 1) {
            throw new IllegalArgumentException("Vikten måste vara minst 1 gram, men var " + weightGrams + ".");
        }

        if (subtotal >= FREE_SHIPPING_FROM) {
            return 0;
        }

        if (weightGrams <= 500) {
            return 39;
        }

        if (weightGrams <= 2000) {
            return 69;
        }

        return 129;
    }
}
```

Och testerna för gränserna:

```java
@ParameterizedTest
@CsvSource({"500, 39", "501, 69", "2000, 69", "2001, 129"})
void calculateAroundTheWeightLimits(int grams, int expected) {
    assertEquals(expected, new ShippingCalculator().calculate(grams, 100));
}

@Test
void calculateFiveHundredKronorOrMoreIsFree() {
    assertEquals(0, new ShippingCalculator().calculate(3000, 500));
}

@Test
void calculateZeroGramsThrows() {
    assertThrows(IllegalArgumentException.class, () -> new ShippingCalculator().calculate(0, 100));
}
```

Observera var gränsfallen kom ifrån: 500 och 501, 2 000 och 2 001 stod i testlistan, inte i koden. Därför ger TDD bra gränstester nästan gratis. Mer om gränser finns i [Vad kan gå fel?](edge-cases.md).

## Verktyg 3: buggen först

Det här är den bästa användningen av TDD i verkligheten. En kund hör av sig:

> *"Jag hade kupongen JULANKA10 som gäller till 31 december. Jag handlade den 31:a och fick ingen rabatt!"*

Frestelsen är att öppna koden och leta. Gör inte det. **Skriv först ett test som återskapar buggen.**

```java
@Test
void calculateOnTheLastDayStillGivesTheDiscount() {
    var coupon = new Coupon("JULANKA10", 10, new BigDecimal("200"), LocalDate.of(2026, 12, 31));

    BigDecimal discount = new DiscountCalculator()
        .calculate(coupon, new BigDecimal("400"), LocalDate.of(2026, 12, 31));

    assertEquals(new BigDecimal("40"), discount);
}
```

En liten Java-fälla: `BigDecimal.equals` jämför även antalet decimaler, så `new BigDecimal("40")` och `new BigDecimal("40.0")` är inte lika. Därför avrundar vi till noll decimaler i koden, så att `assertEquals` får samma form på båda sidor.

Koden i det här läget har en bugg som ingen ännu hittat:

```java
public record Coupon(String code, int percent, BigDecimal minimumOrder, LocalDate expiresOn) {
}

public class DiscountCalculator {

    public BigDecimal calculate(Coupon coupon, BigDecimal subtotal, LocalDate today) {
        if (!today.isBefore(coupon.expiresOn())) {
            return BigDecimal.ZERO;
        }
        if (subtotal.compareTo(coupon.minimumOrder()) < 0) {
            return BigDecimal.ZERO;
        }

        return subtotal
            .multiply(BigDecimal.valueOf(coupon.percent()))
            .divide(BigDecimal.valueOf(100), 0, RoundingMode.HALF_UP);
    }
}
```

`RoundingMode.HALF_UP` avrundar halvor uppåt, och `0` är antalet decimaler: hela kronor.

🔴 Testet blir rött:

```text
org.opentest4j.AssertionFailedError: expected: <40> but was: <0>
```

Buggen är bekräftad, och du vet att testet fångar den. 🟢 Ändra `!today.isBefore(coupon.expiresOn())` till `today.isAfter(coupon.expiresOn())` på första raden i metoden, och testet blir grönt. Nu kan buggen aldrig komma tillbaka utan att någon märker det.

Ordningen är viktig. Hade du fixat först och skrivit testet sedan hade du aldrig sett testet rött, och då vet du inte om det hade upptäckt buggen.

## Ping-pong i par

Programmerar ni två och två fungerar ping-pong bra:

1. A skriver ett test (rött).
2. B skriver koden (grönt).
3. Byt. B skriver nästa test, A skriver koden.
4. Städa tillsammans.

Ingen kan hoppa över "rött", och båda är med hela tiden. Ni märker fort om ni tänker olika, och det är det som gör det värt besväret.

## När TDD inte lönar sig

| Läge | Varför |
|---|---|
| Du utforskar och vet inte hur lösningen ser ut | Gränssnittet ändras tre gånger. Skissa först. |
| Rent visuellt, till exempel layouten på ett fönster | Svårt att uttrycka som test. |
| Engångsskript | Testet kostar mer än skriptet. |
| Mest anrop till tredjepartsbibliotek | Du testar biblioteket. |

## Testerna är specifikationen

När testlistan är klar *är den specifikationen*. Ge testfilen till en kollega, eller till en AI, utan koden, och be om en implementation. Är testerna bra blir koden rätt. Är de dåliga blir koden fel, men på ett sätt som visar vad som saknas.

## Proffstips

Det farligaste steget är mellan rött och grönt, för där vill alla hoppa direkt till den "riktiga" lösningen. Gör inte det. Skriver du femtio rader för att få ett test grönt var testet för stort. Dela det. Det är som att baka: ett lager i taget, inte hela tårtan i ugnen på en gång.

## Övningar

1. 🟢 Skriv en testlista för en rabattkupong: procent av varorna, avrundat till hela kronor (halvor uppåt), ett minsta köp, och sista giltiga dagen gäller fortfarande. Börja med listan, inte med koden.
2. 🟡 Bygg `DiscountCalculator` med fake it och triangulering, ett test i taget från din lista.
3. 🔴 Ta en bugg du har rättat i något eget projekt. Skriv testet som hade fångat den, och bekräfta att det är rött när du backar fixen.

## Vidare

- [TDD](tdd.md): grunden i rytmen.
- [Bra tester och testtäckning](test-quality.md): hur du vet att testerna är värda något.
