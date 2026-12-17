---
title: Integrationstester
description: "Varje del har gröna tester, och ändå står släden kvar på marken. Integrationstester hittar felen som sitter mellan delarna."
parent: Testa din kod
nav_order: 110
---

# Integrationstester

Tomtens verkstad har många små delar. En våg som väger presenter. En släde som lastas. En planerare som ser till att de två pratar med varandra. Varje del har sina egna tester, och varje test är grönt. Det är en fin känsla.

Men ingen har frågat: **funkar delarna ihop?**

## När du läst detta ska du kunna

- förklara vad ett integrationstest testar som ett unit test inte kan se
- skriva ett integrationstest med riktiga delar i stället för låtsasdelar
- känna igen den vanligaste typen av fel som sitter *mellan* delar

## TL;DR

- Ett **unit test** testar en bit med låtsasgrannar. Ett **integrationstest** sätter ihop riktiga delar och testar att de fungerar tillsammans.
- Felen som integrationstester hittar sitter i sömmarna: olika enheter, olika format, olika antaganden.
- De är långsammare och svårare att felsöka än unit tests, så du skriver färre av dem. Se [testpyramiden](test-pyramid.md).

---

## Två delar som båda har rätt

Först vågen. Den mäter i gram:

```java
public interface Scale {
    int weigh(String present);
}

public class PresentScale implements Scale {

    private final Map<String, Integer> grams = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);

    public PresentScale() {
        grams.put("nallebjörn", 450);
        grams.put("tåg", 1200);
        grams.put("cykel", 14000);
    }

    // Vågen mäter i GRAM
    @Override
    public int weigh(String present) {
        Integer weight = grams.get(present);
        if (weight == null) {
            throw new IllegalArgumentException("Okänd present: " + present);
        }
        return weight;
    }
}
```

Sedan släden. Den räknar i kilo:

```java
public interface Loader {
    boolean canLift(Collection<Integer> weights);
}

public class SleighLoader implements Loader {

    public static final int MAX_WEIGHT = 500;

    // Släden räknar i KILO
    @Override
    public boolean canLift(Collection<Integer> weights) {
        return weights.stream().mapToInt(Integer::intValue).sum() <= MAX_WEIGHT;
    }
}
```

Och planeraren som kopplar ihop dem:

```java
public class SleighPlanner {

    private final Scale scale;
    private final Loader loader;

    public SleighPlanner(Scale scale, Loader loader) {
        this.scale = scale;
        this.loader = loader;
    }

    public boolean canLoad(Collection<String> presents) {
        List<Integer> weights = presents.stream().map(scale::weigh).toList();
        return loader.canLift(weights);
    }
}
```

Vågen svarar `450` för en nallebjörn, och det är rätt: 450 gram. Släden tål `500`, och det är också rätt: 500 kilo. Ingen av klasserna har gjort något fel.

Ser du felet ändå? Det sitter *mellan* dem.

## Ett unit test ser bara sin egen bit

Ett unit test för planeraren byter ut grannarna mot låtsasdelar. Här är släden en hjälpklass som alltid säger ja:

```java
class SleighPlannerUnitTest {

    private static class AlwaysYesLoader implements Loader {
        @Override
        public boolean canLift(Collection<Integer> weights) {
            return true;
        }
    }

    @Test
    void canLoad_loaderSaysYes_returnsTrue() {
        var planner = new SleighPlanner(new PresentScale(), new AlwaysYesLoader());

        assertTrue(planner.canLoad(List.of("nallebjörn", "tåg")));
    }
}
```

Grönt. Och helt ointressant för just det här felet, för låtsasdelen säger det du bett den säga, inte det den riktiga delen hade sagt.

## Integrationstestet: riktiga delar, inga låtsasdelar

Nu sätter vi ihop planeraren med den riktiga vågen och den riktiga släden:

```java
class SleighIntegrationTest {

    @Test
    void canLoad_teddyAndTrain_fitsOnTheSleigh() {
        // Riktiga delar, inga låtsasdelar
        var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

        boolean result = planner.canLoad(List.of("nallebjörn", "tåg"));   // 450 g + 1200 g = 1,65 kg

        assertTrue(result);
    }
}
```

En nallebjörn och ett tåg väger 1,65 kilo. Släden tål 500 kilo. Det borde gå galant. Men:

```
expected: <true> but was: <false>
```

Rött! Planeraren skickar `450` och `1200` till släden. Släden tror att det är kilo, räknar ihop 1650 kilo och vägrar lyfta. Felet syntes aldrig i unit testet, för där svarade släden vad vi sa åt den att svara.

Det här är inget unikt för tomten. Det är ett av de vanligaste felen i riktiga system: två delar som var för sig är rätt men tolkar samma siffra olika. Och Java hjälper dig inte: båda sidor är bara `int`.

## Lagningen: låt enheten stå i namnet

Lösningen är liten. Vi skriver enheten i namnet, så att ingen behöver gissa:

```java
public interface Scale {
    int weighInGrams(String present);
}

public class SleighLoader implements Loader {

    public static final int MAX_WEIGHT_IN_GRAMS = 500_000;   // 500 kilo

    @Override
    public boolean canLift(Collection<Integer> weightsInGrams) {
        return weightsInGrams.stream().mapToInt(Integer::intValue).sum() <= MAX_WEIGHT_IN_GRAMS;
    }
}
```

(`PresentScale` och `SleighPlanner` byter motsvarande namn, `weigh` blir `weighInGrams`.) Kör om, och integrationstestet blir grönt. Nästa utvecklare som läser `canLift(weightsInGrams)` behöver inte gissa.

## Unit test eller integrationstest?

| | Unit test | Integrationstest |
|---|---|---|
| Vad testas | en liten bit (en klass, en metod) | flera riktiga delar ihop |
| Grannarna | låtsasdelar | riktiga delar |
| Hastighet | millisekunder | ofta längre |
| Hittar | fel i en bit | fel *mellan* bitar |
| Klassiska fel | fel logik | olika enheter, format, antaganden |

Tänk på en bilfabrik. Varje del klarar sin egen provning: motorn startar, bromsarna bromsar. Först när någon sätter ihop bilen och provkör den upptäcker man att bromsslangen inte når fram.

## Proffsens tips

Fråga dig vid varje sömn i koden: *vem tror vad om den andra?* Enheter, format (datum, decimaltecken), tidszoner och "kan det vara null?" är klassikerna. Skriv ett integrationstest för varje sömn som blir dyr om den spricker, och låt unit tests ta resten.

Och när något väl gått sönder i en sömn: skriv testet så långt ner i pyramiden som det går. Här hade integrationstestet kunnat ersättas av ett unit test på `SleighLoader` med ett gränsvärde, om enheten från början stått i namnet.

## Nästa steg

- Sömmen mot en databas är den vanligaste: [Testa mot en databas med SQLite i minnet](testing-with-sqlite.md).
- Hur många av varje sorts test ska du ha? [Testpyramiden](test-pyramid.md).

## Övningar

1. 🟢 Lägg till `"cykel"` (14 000 gram) i listan och förutsäg resultatet innan du kör testet. Lägg sedan till en andra och en tredje cykel tills släden inte längre orkar. Hur många går det?
2. 🟢 Byt namnet `weighInGrams` tillbaka till `weigh` och bortse från enheten. Vilket av testerna (unit eller integration) varnar dig om du råkar blanda ihop enheterna igen?
3. 🟡 Hitta en sömn i ett eget projekt där två delar kan tolka samma värde olika (datum, pengar, enhet). Skriv ett integrationstest som sätter ihop dem.
