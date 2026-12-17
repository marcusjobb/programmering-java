---
title: Prompta för testbar kod
description: "En prompt är en specifikation, inte en önskan. Fem delar i en bra prompt, och flödet där du skriver testerna först och låter AI:n skriva koden efteråt."
parent: Ren kod
nav_order: 60
---

# Prompta för testbar kod

[Granska det AI skriver](reviewing-ai-code.md) visade att AI:ns kod måste granskas. Frågan här är: **kan du få bättre kod redan från början?** Ja, men inte genom att be snällare. Genom att ge AI:n det du redan lärt dig att skriva först: testerna.

> Som på förra sidan: koden är skriven som träningsmaterial, i den stil en AI-assistent kan svara i. Din egen AI svarar annorlunda. Kör gärna samma prompt och jämför.

## När du läst detta ska du kunna

- Skriva en prompt med sammanhang, uppgift, regler, begränsningar och tester
- Använda red-green-refactor med en AI som medspelare
- Kontrollera att dina tester faktiskt skyddar koden
- Känna till fällorna: ändrade tester, påhittade paket och data som lämnar datorn

## Prompten är en specifikation

Den här prompten gav oss `AiGiftWrapService` med sex problem:

> *"Skriv en klass som räknar ut priset för presentinslagning i en webbshop."*

Det är en önskan, inte en specifikation. AI:n fyller alla luckor med gissningar: vilken valuta, vilket tak, vilken rea, vilken klocka? Och den gissar självsäkert. Det är som att ge uppdraget till en praktikant som aldrig varit i butiken. Du får det du frågar efter, inte det du menar.

## Fem delar i en bra prompt

| Del | Frågan den svarar på | Exempel |
|---|---|---|
| **Sammanhang** | Var ska koden leva? | "Java 21, Maven, JUnit 5, en webbshop för begagnade gummiankor" |
| **Uppgift** | Vad ska den göra? | "Räkna ut priset för presentinslagning" |
| **Regler** | Vad gäller, med siffrorna? | Kundens mejl, ordagrant |
| **Begränsningar** | Hur ska den vara byggd? | "`BigDecimal` för pengar, `DateProvider` i konstruktorn, ingen `LocalDate.now()`, inga magiska tal" |
| **Tester** | Hur vet vi att den är klar? | Dina färdiga tester, och "alla ska bli gröna" |

Den sista delen är den viktigaste. Den förvandlar prompten från en önskan till ett **kontrakt**.

## Flödet: test först, även med AI

Det är samma red-green-refactor som i [TDD](../testing/tdd.md), med en ny medspelare:

1. **Kravlistan.** Läs kundens mejl. Vilka regler finns, och var går gränserna?
2. **Testlistan.** Skriv ner testerna som *namn* innan du skriver kod.
3. **Testerna.** Skriv dem på riktigt. De är röda, för klassen finns inte än.
4. **Prompten.** Klistra in kraven, begränsningarna och testerna. Be om *bara* klassen.
5. **Granska.** Kör testerna. Gå sedan igenom [checklistan](reviewing-ai-code.md#granskningschecklistan), för gröna tester är nödvändigt men inte tillräckligt.

Du bestämmer vad som är rätt. AI:n skriver rutinkoden.

## Steg 1–2: kravlistan blir testlistan

Från kundens mejl ("25 kr per anka, aldrig mer än 100 kr per beställning. Under julrean gratis om varorna kostar minst 300 kr"):

- 1 anka kostar 25 kr, 2 ankor 50 kr
- 4 ankor kostar 100 kr, och **5 och 10 ankor också** (taket ligger kvar)
- taket gäller **hela beställningen**, inte varje rad
- tom beställning kostar 0 kr
- under rean: 299,99 kr i varor betalar, **300 kr är gratis**
- rean börjar **26 december** och slutar **6 januari**: testa dagen före, första dagen, sista dagen och dagen efter
- `null` ska ge ett fel och inte tyst gratis inslagning

Det är precis gränsfallslistan från problem 4, 5 och 6 på förra sidan. Du hittar dem innan koden finns.

## Steg 3: testerna, röda

Klockan måste kunna bytas ut i testet. Därför finns ett gränssnitt:

```java
package giftwrap;

import java.time.LocalDate;

public interface DateProvider {
    LocalDate today();
}
```

Java har `java.time.Clock` inbyggd, och i ett riktigt projekt kan du lika gärna skicka in en `Clock` och använda `Clock.fixed(...)` i testet. Vi använder ett eget litet gränssnitt här för att visa hur ett låtsasobjekt fungerar.

Testerna. Klockan ersätts med Mockito, ett bibliotek för att skapa låtsasobjekt (beroendet `mockito-junit-jupiter`). Parametriserade tester (`@ParameterizedTest` med `@CsvSource`) är JUnit 5:s motsvarighet till C#:s `Theory` med `InlineData`:

```java
package giftwrap;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class GiftWrapPricerTests {
    private static final LocalDate NORMAL_DAY = LocalDate.of(2026, 12, 22);
    private static final LocalDate FIRST_SALE_DAY = LocalDate.of(2026, 12, 26);

    private static GiftWrapPricer createPricer(LocalDate today) {
        DateProvider dateProvider = mock(DateProvider.class);
        when(dateProvider.today()).thenReturn(today);
        return new GiftWrapPricer(dateProvider, new SalePeriod());
    }

    private static List<OrderLine> ducks(int quantity, String unitPrice) {
        return List.of(new OrderLine("Klassisk gul anka", new BigDecimal(unitPrice), quantity));
    }

    // BigDecimal.equals jämför även antal decimaler (25 != 25.00), så vi jämför med compareTo
    private static void assertPrice(String expected, BigDecimal actual) {
        assertEquals(0, new BigDecimal(expected).compareTo(actual), "Förväntade " + expected + " men fick " + actual);
    }

    @ParameterizedTest
    @CsvSource({
            "1, 25",
            "2, 50",
            "4, 100",   // taket nås
            "5, 100",   // ...och ligger kvar
            "10, 100"
    })
    void price_normalDay_is25PerDuckButMax100(int ducks, String expected) {
        var pricer = createPricer(NORMAL_DAY);

        assertPrice(expected, pricer.price(ducks(ducks, "49")));
    }

    @Test
    void price_capAppliesToTheWholeOrder_notPerLine() {
        var pricer = createPricer(NORMAL_DAY);
        var lines = List.of(
                new OrderLine("Klassisk gul anka", new BigDecimal("49"), 3),
                new OrderLine("Piratanka", new BigDecimal("89"), 3));

        assertPrice("100", pricer.price(lines));
    }

    @ParameterizedTest
    @CsvSource({
            "299.99, 100",   // en hårsmån under: inte gratis
            "300, 0",        // "minst 300": gränsen är gratis
            "301, 0"
    })
    void price_duringSale_freeFrom300(String subtotal, String expected) {
        var pricer = createPricer(FIRST_SALE_DAY);
        BigDecimal unitPrice = new BigDecimal(subtotal).divide(BigDecimal.valueOf(5));

        assertPrice(expected, pricer.price(List.of(new OrderLine("Klassisk gul anka", unitPrice, 5))));
    }

    @ParameterizedTest
    @CsvSource({
            "2026-12-25, 100",   // dagen före rean
            "2026-12-26, 0",     // första dagen
            "2027-01-06, 0",     // sista dagen
            "2027-01-07, 100"    // dagen efter
    })
    void price_saleDates_includeBothFirstAndLastDay(LocalDate today, String expected) {
        var pricer = createPricer(today);

        assertPrice(expected, pricer.price(ducks(5, "100")));
    }

    @Test
    void price_emptyOrder_isZero() {
        var pricer = createPricer(NORMAL_DAY);

        assertPrice("0", pricer.price(List.of()));
    }

    @Test
    void price_null_throws() {
        var pricer = createPricer(NORMAL_DAY);

        assertThrows(NullPointerException.class, () -> pricer.price(null));
    }
}
```

Klockan är en `DateProvider` som du ersätter i testet. Det går bara om klassen *tar emot* klockan. Testet tvingar fram designen.

Två saker som skiljer sig från C#-versionen. `BigDecimal.equals` räknar `25` och `25.00` som olika, så hjälpmetoden `assertPrice` jämför med `compareTo`. Och `null` ger i Java idiomatiskt en `NullPointerException` (via `Objects.requireNonNull`), inte en särskild "argument null"-exception.

## Steg 4: prompten

Så här kan den se ut, med kravet och testerna inklistrade:

```text
Sammanhang: Java 21, Maven, JUnit 5. Webbshop för begagnade gummiankor.

Uppgift: Skriv klassen GiftWrapPricer med metoden
BigDecimal price(List<OrderLine> lines).

Regler (från kunden):
Presentinslagning kostar 25 kr per anka, men aldrig mer än 100 kr per
beställning. Under julrean (26 december till och med 6 januari) är
inslagningen gratis om varorna kostar minst 300 kr.

Begränsningar:
- BigDecimal för pengar, inget double
- klockan ska komma in som DateProvider i konstruktorn, ingen LocalDate.now()
- namngivna konstanter, inga magiska tal
- ingen try/catch som döljer fel
- skriv bara klassen, ändra inte testerna

Här är testerna. Alla ska bli gröna:
<klistra in GiftWrapPricerTests.java>
```

De två sista raderna under Begränsningar är viktigare än de låter. Mer om det längre ner.

## Steg 5: svaret och granskningen

Så här kan ett svar se ut:

```java
package giftwrap;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

/**
 * Priset för presentinslagning. 25 kr per anka, aldrig mer än 100 kr per beställning.
 * Under julrean är inslagningen gratis om varorna kostar minst 300 kr.
 */
public final class GiftWrapPricer {
    private static final BigDecimal PRICE_PER_DUCK = new BigDecimal("25");
    private static final BigDecimal MAX_PER_ORDER = new BigDecimal("100");
    private static final BigDecimal FREE_FROM_SUBTOTAL = new BigDecimal("300");

    private final DateProvider dateProvider;
    private final SalePeriod salePeriod;

    public GiftWrapPricer(DateProvider dateProvider, SalePeriod salePeriod) {
        this.dateProvider = dateProvider;
        this.salePeriod = salePeriod;
    }

    public BigDecimal price(List<OrderLine> lines) {
        Objects.requireNonNull(lines, "lines");

        BigDecimal subtotal = lines.stream()
                .map(line -> line.unitPrice().multiply(BigDecimal.valueOf(line.quantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        int ducks = lines.stream().mapToInt(OrderLine::quantity).sum();

        if (salePeriod.isActive(dateProvider.today()) && subtotal.compareTo(FREE_FROM_SUBTOTAL) >= 0) {
            return BigDecimal.ZERO;
        }

        return PRICE_PER_DUCK.multiply(BigDecimal.valueOf(ducks)).min(MAX_PER_ORDER);
    }
}
```

```java
package giftwrap;

import java.time.LocalDate;

/** Julrea: 26 december till och med 6 januari, båda dagarna inkluderade. */
public final class SalePeriod {
    public boolean isActive(LocalDate date) {
        boolean lateDecember = date.getMonthValue() == 12 && date.getDayOfMonth() >= 26;
        boolean earlyJanuary = date.getMonthValue() == 1 && date.getDayOfMonth() <= 6;
        return lateDecember || earlyJanuary;
    }
}
```

Vi körde alla 15 tester i `GiftWrapPricerTests` mot de här klasserna: **alla gröna**. (Mockito skriver på JDK 21 en varning om att den laddar en Java-agent dynamiskt. Det är bara en varning, och testerna körs ändå.) Men det är inte klart bara för att det är grönt. Gå igenom checklistan:

1. Kompilerar den? Ja.
2. `BigDecimal` och `DateProvider`? Ja.
3. Namngivna konstanter? `PRICE_PER_DUCK`, `MAX_PER_ORDER`, `FREE_FROM_SUBTOTAL`. Ja.
4. Ett ansvar? Klassen räknar pris. Reglerna för *vilka dagar* ligger i `SalePeriod`.
5. Gränsfall? Täckta, för du skrev dem först.
6. Inga tomma `catch`? Ja. `null` ger `NullPointerException`.
7. Skulle testerna reagera om jag förstörde koden? Det kollar vi nu.

## Bevisa att testerna biter

Vi ändrade klassen på fem sätt, ett i taget, och körde testerna. Varje ändring är en bugg som en AI eller en trött människa kunde ha skrivit:

| Ändring | Röda tester av 15 |
|---|---|
| `>= 0` blev `> 0` (exakt 300 kr) | 1 |
| Taket borttaget | 6 |
| Taket 101 i stället för 100 | 6 |
| 26 december räknas inte som rea | 3 |
| 6 januari räknas inte som rea | 1 |

Alla fem fångades. Jämför med AI-testet från förra sidan, som var grönt även när priset blev tio gånger för högt. Det är skillnaden mellan ett test som *körs* och ett test som *skyddar*.

## Fällor när du promptar

- **AI:n "fixar" testet i stället för koden.** Får den ett rött test kan den ändra testet så att det blir grönt. Därför står det i prompten: *ändra inte testerna*. Kolla alltid `git diff` på testfilen innan du litar på ett grönt resultat.
- **Påhittade metoder och paket.** Kompilatorn fångar metoden som inte finns. Se upp med *beroenden* i `pom.xml` som inte finns, och med kod för en annan version av ramverket än den du kör.
- **Kontext som saknas.** AI:n ser bara det du klistrar in. Den vet inte vad din kodbas redan har, och kan uppfinna en `Money`-klass som du redan har i annan form.
- **För stora steg.** Be om en klass i taget, med tester. Ett helt system i ett svar går inte att granska.
- **Det du klistrar in lämnar datorn.** Se rutan nedan.

> **GDPR och nycklar.** Klistra aldrig in personuppgifter, kunddata, lösenord, API-nycklar eller innehållet i en `.env` i en AI-tjänst. Är du osäker på vad din skola eller arbetsgivare tillåter: fråga innan du klistrar. Behöver du visa hur datan ser ut, hitta på data som liknar den (Kalle, Pelle och Tjalle), aldrig riktiga personer.

## Och vad testade vi inte?

Fråga dig själv innan du är nöjd: **vad glömde vi?** Vad händer med en rad där `quantity` är `-1`? Vi körde det mot `GiftWrapPricer` en vanlig dag och fick **−25**: negativ inslagning, alltså pengar tillbaka. Vi skrev inget test för det, så AI:n hade rätt att göra vad som helst. En bra vana: när testerna är gröna, be AI:n lista vad de *inte* täcker, och bedöm själv om den har rätt.

## Prompt-mallen

```text
Sammanhang:    <språk, ramverk, vad systemet gör>
Uppgift:       <en klass, en metod>
Regler:        <kundens text, med siffrorna>
Begränsningar: <BigDecimal, DateProvider, inga magiska tal, inga tomma catch,
                ändra inte testerna>
Tester:        <dina färdiga tester, "alla ska bli gröna">
```

## Trade-offs

- **Bra:** testerna är specifikationen, så AI:n kan inte gissa sig förbi dem. Du ser direkt om svaret håller.
- **Mindre bra:** det tar längre tid att skriva testerna först än att be om kod. Det är en investering som betalar sig första gången någon ändrar en regel.
- **När lönar det sig inte?** För ett engångsskript som du kastar efter lunch. Skriv inte tester till allt, men tänk efter vad som händer när skriptet blir kvar i tre år.

Se en prompt som en beställning till en entreprenör: en bra beställning har mått, material och en besiktning. Receptet ger inte kladdkakan, ugnen gör det, men utan receptet vet du inte vad du ska titta efter när du tar ut den.

## Övningar

1. Skriv en testlista (bara namn) för ett eget krav med två gränser. Hitta minst fem gränsfall.
2. Skriv testerna, ge dem till en AI med prompt-mallen och kör dem. Titta på `git diff` på testfilen.
3. Förstör AI:ns kod på tre sätt, ett i taget. Hur många tester blir röda?
4. Lägg till ett test för `quantity = -1`. Vad bör metoden göra?

## Nästa steg

Orkar du inte skriva samma begränsningar i varje prompt? Se [Regler för AI i projektet](agents-md.md).
