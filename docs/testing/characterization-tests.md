---
title: Karaktärstester
description: "Så testar du kod som redan finns och saknar tester, innan du rör den: skriv ner vad koden gör i dag, och städa sedan med testerna som skyddsnät."
parent: Testa din kod
nav_order: 55
---

# Karaktärstester: testa kod som redan finns

Du får ett jobb på ett företag. Där finns en metod som räknar ut porto. Den är rörig, ingen vet exakt vad den gör, och det finns **inga tester**. Chefen säger: "Gör den lite renare, men den får inte sluta fungera."

Du kan inte refaktorera kod du inte har tester för, för då vet du inte om du förstört något. Och du kan inte skriva tester utifrån hur koden *borde* bete sig, för du vet inte vad som är rätt.

> "Legacy code is simply code without tests."
>
> Michael Feathers, *Working Effectively with Legacy Code* (2004)

Lägg märke till vad Feathers *inte* säger. Legacy betyder inte gammal kod och inte ful kod. Det betyder kod som du inte kan ändra med trygghet. Med den definitionen kan kod du skrev förra veckan vara legacy, och kod från 2014 helt okej att jobba i, om den har tester.

Lösningen heter **karaktärstester** (characterization tests, ett begrepp från Feathers bok).

## När du läst detta ska du kunna

- Förklara skillnaden mellan ett karaktärstest och ett vanligt test.
- Skriva karaktärstester utan att veta vad som är "rätt".
- Refaktorera med testerna som skyddsnät.
- Avgöra när metoden *inte* passar.

## TL;DR

1. Skriv ett test med ett fel värde, kör det och läs vad koden svarar.
2. Klistra in svaret som förväntat värde. Upprepa tills grenarna är täckta.
3. Fixa **inga** buggar. Skriv ner dem.
4. Refaktorera i små steg och kör testerna efter varje.
5. Byt sedan karaktärstesterna mot riktiga tester av vad koden *ska* göra.

---

## Vad är ett karaktärstest?

Ett vanligt test säger: "så här **ska** koden bete sig". Ett karaktärstest säger: "så här **beter sig** koden just nu".

Det är samma sorts test som du redan skriver: `@Test` eller `@ParameterizedTest`, Arrange, Act, Assert. Skillnaden är bara **var du får det förväntade värdet ifrån**. Du tar det inte från en kravlista. Du tar det genom att köra koden och se vad den svarar.

| | Vanligt test | Karaktärstest |
|---|---|---|
| Förväntat värde kommer från | Kravet, det koden ska göra | Koden, det den faktiskt gör |
| Används för | Att bygga ny kod (TDD) | Att få skydd runt kod som redan finns |
| Mål | Rätt beteende | **Oförändrat** beteende |

## Koden

Här är den röriga metoden. Ingen har tester på den. Namnen är på svenska, för det är så de ser ut i verkligheten ibland, och portot räknas i hela kronor:

```java
package porto;

public final class Porto {

    private Porto() {
    }

    public static int berakna(int gram, String land, boolean medlem) {
        int p;
        if (gram < 500) p = 29;
        else if (gram < 2000) p = 59;
        else p = 99;
        if (!land.equals("SE")) p = p * 2;
        if (medlem) p = p - 10;
        if (gram == 0) p = 0;
        return p;
    }
}
```

Lägg märke till `!land.equals("SE")`. I Java jämför du text med `equals`. Skriver du `land != "SE"` jämför du i stället om det är *samma objekt*, och det ger fel svar så fort texten kommer från någon annanstans.

Fråga dig inte först "vad ska den göra?". Fråga: "vad gör den?".

## Så gör du, steg för steg

**Steg 1. Välj ett anrop och skriv testet med ett värde du vet är fel.** Du vet inte svaret, så skriv något orimligt, till exempel `-1`:

```java
@Test
void beraknaMed120GramSverigeIckeMedlem() {
    int actual = Porto.berakna(120, "SE", false);

    assertEquals(-1, actual);
}
```

**Steg 2. Kör testet. Det blir rött, och det är meningen.** Testet berättar vad koden svarar:

```text
org.opentest4j.AssertionFailedError: expected: <-1> but was: <29>
```

**Steg 3. Kopiera det koden svarade in som förväntat värde.**

```java
assertEquals(29, actual);
```

Kör igen. Grönt. Du har *dokumenterat* ett beteende.

**Steg 4. Upprepa för fler fall tills du täckt koden.** Här hjälper `@ParameterizedTest`. Varje rad är ett fall du har kört och sett svaret på:

```java
class PortoCharacterizationTest {

    @ParameterizedTest
    @CsvSource({
        "120, SE, false, 29",
        "120, SE, true, 19",
        "120, NO, false, 58",
        "120, NO, true, 48",
        "500, SE, false, 59",
        "2000, SE, false, 99",
        "0, SE, true, 0"
    })
    void beraknaBeterSigSomIdag(int gram, String land, boolean medlem, int expected) {
        int actual = Porto.berakna(gram, land, medlem);

        assertEquals(expected, actual);
    }
}
```

Tänk på gränsvärdena: 500 och 2000 gram är där `<` byter väg, så de ska med. Rader som `0 gram` är de som kommer överraskande.

**Steg 5. Titta på vad du fått reda på.**

- `NO` med medlemskap kostar **48**. Först dubblas portot (58), sedan dras 10 kr av. Är det rätt? Kanske ska rabatten dras av *före* dubbleringen. Ingen vet.
- `0 gram` ger alltid 0, även för medlemmar. Kanske en avsikt, kanske en bugg.

## Regeln: fixa inga buggar medan du karaktärstestar

Hittar du något som ser fel ut: **skriv ner det, ändra det inte.**

Testet ska beskriva beteendet som det är, med buggen och allt. Fixar du buggen nu vet du inte längre om ett rött test beror på din refaktorering eller på din buggfix. Du har förlorat skyddsnätet.

1. Låt testet vara grönt med det "konstiga" värdet.
2. Lägg en kommentar eller en punkt i backloggen: "NO + medlem ger 48, rätt?".
3. Refaktorera klart.
4. **Därefter** tar du upp buggen som en egen ändring, med ett vanligt test först. Se [TDD i praktiken](tdd-in-practice.md#verktyg-3-buggen-först).

Samma regel gäller i versionshanteringen: en refaktorering ändrar struktur, en buggfix ändrar beteende. Blandar du dem i samma commit kan ingen se vilket som orsakade vad.

## Nu kan du refaktorera

Med de sju testerna gröna får du städa:

```java
public static int berakna(int gram, String land, boolean medlem) {
    if (gram == 0) {
        return 0;
    }

    int porto = viktPorto(gram);
    if (!land.equals("SE")) {
        porto *= 2;
    }
    if (medlem) {
        porto -= 10;
    }
    return porto;
}

private static int viktPorto(int gram) {
    if (gram < 500) {
        return 29;
    }
    if (gram < 2000) {
        return 59;
    }
    return 99;
}
```

Kör testerna efter varje liten ändring. Är allt grönt har beteendet bevarats. Blir något rött ändrade du något du inte menade, och du ser exakt vilket fall det var.

Kolla att du fick med `gram == 0` rätt. I originalet kom den raden sist, här kommer den först. Det spelar ingen roll för resultatet, och det är testet `(0, "SE", true, 0)` som visar att du fortfarande får samma svar.

Ordningen på uträkningar kan vara affärslogik, även när ingen skrivit ner det. Byter du ordning på två avdrag "för att det blir snyggare" kan priset ändras med några kronor, och ingen märker det i en kodgranskning. Testerna märker det.

## Hur vet du att du testat tillräckligt? Använd täckning

Här är [testtäckning](test-quality.md#testtäckningens-lögn) riktigt användbar. Kör täckning på dina karaktärstester (JaCoCo, som visas i den länkade sidan) och titta efter **röda rader** och **obesökta grenar** i metoden du ska refaktorera. Är en gren röd har du inget test som skyddar den. Lägg till ett fall som går dit.

Men kom ihåg att täckning inte bryr sig om dina `assert`. Varje karaktärstest måste ha en som kontrollerar det svar du såg.

## När passar det, och när inte?

Bra när:

- Koden finns redan, saknar tester och du ska ändra eller städa den.
- Du förstår inte riktigt vad koden gör och vill ta reda på det.
- Du ska byta ut något (ett bibliotek, en databas, en algoritm) och vill veta att svaret blir detsamma.

Inte lika bra när:

- Koden är ny. Då skriver du testerna först (TDD) utifrån kravet.
- Du vet exakt vad som är rätt. Då skriver du ett vanligt test.
- Koden har slumpmässiga eller tidsberoende svar (`LocalDate.now()`, `Random`). Då måste du först göra dem styrbara, se [Dolda beroenden](hidden-dependencies.md).

Karaktärstester är **tillfälliga stödhjul**. Efter refaktoreringen byter du dem gradvis mot vanliga tester som beskriver vad koden *ska* göra, och då kan du också bestämma vad som var bugg.

## Och när AI skriver koden åt dig?

Samma metod gäller. Ber du en AI att städa en gammal metod: skriv karaktärstesterna **först**. Då kan du köra dem när AI:n är klar och se direkt om beteendet har ändrats. Utan dem får du lita på att den gjort rätt, och det vet du inte.

## Prova själv

1. 🟢 Lägg till ett karaktärstest för `berakna(120, "NO", true)` med ett fel värde först, och läs vad koden svarar.
2. 🟡 Vad är skillnaden mellan ett karaktärstest och ett vanligt test, om båda ser likadana ut i koden?
3. 🔴 Hitta en metod i ett eget projekt som du är rädd för att röra. Vad hade du behövt för att våga?

## Vidare

- [TDD](tdd.md) och [TDD i praktiken](tdd-in-practice.md): när koden är ny.
- [Bra tester och testtäckning](test-quality.md)
