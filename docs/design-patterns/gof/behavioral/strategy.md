---
title: Strategy
description: "Du har redan sett grunderna i det här mönstret på Factory och Strategy — den här sidan går lite djupare med ett fullständigt exempel och sätter det i sitt…"
parent: "Beteendemönster (Behavioral)"
nav_order: 90
---

# Strategy

Den här sidan visar Strategy med ett fullständigt exempel och sätter det i sitt GoF-sammanhang.

## Problemet

Du har flera sätt att göra samma sak (olika betalningsmetoder, olika sorteringsordningar) och vill kunna byta metod vid körning, utan en lång `if`/`switch`-kedja som växer för varje ny variant.

## Lösningen

```java
import java.math.BigDecimal;

@FunctionalInterface
interface BetalningsStrategi {
    void betala(BigDecimal belopp);
}

class KreditkortsBetalning implements BetalningsStrategi {
    @Override
    public void betala(BigDecimal belopp) { System.out.println("Betalade " + belopp + " kr med kreditkort"); }
}

class PayPalBetalning implements BetalningsStrategi {
    @Override
    public void betala(BigDecimal belopp) { System.out.println("Betalade " + belopp + " kr med PayPal"); }
}

// Context – använder en strategi, vet inget om HUR den faktiskt betalar
class Kundvagn {
    private BetalningsStrategi betalningsMetod = new KreditkortsBetalning();

    void setBetalningsMetod(BetalningsStrategi metod) { betalningsMetod = metod; }

    void checkaUt(BigDecimal totalbelopp) { betalningsMetod.betala(totalbelopp); }
}
```

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class StrategyDemo {
    public static void main(String[] args) {
        var vagn = new Kundvagn();
        vagn.setBetalningsMetod(new PayPalBetalning());
        vagn.checkaUt(new BigDecimal("499"));   // Betalade 499 kr med PayPal

        // Ett gränssnitt med en metod kan skrivas som lambda
        vagn.setBetalningsMetod(belopp -> System.out.println("Swishade " + belopp + " kr"));
        vagn.checkaUt(new BigDecimal("49"));    // Swishade 49 kr

        // Comparator är Strategy: sorteringsordningen skickas in
        var namn = new ArrayList<>(List.of("Pelle", "Kalle", "Tjalle"));
        namn.sort(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()));
        System.out.println(namn);               // [Kalle, Pelle, Tjalle]
    }
}
```

Utskrift:

```text
Betalade 499 kr med PayPal
Swishade 49 kr
[Kalle, Pelle, Tjalle]
```

Byt betalningsmetod genom att sätta en annan `BetalningsStrategi` — `Kundvagn` ändras aldrig, oavsett hur många betalningssätt som läggs till. Eftersom gränssnittet har en enda metod (`@FunctionalInterface`) räcker en lambda när strategin är liten.

## Komponenterna, formellt

| Roll | I exemplet |
|---|---|
| **Strategy** | `BetalningsStrategi` — gränssnittet för algoritmen |
| **ConcreteStrategy** | `KreditkortsBetalning`, `PayPalBetalning` — konkreta implementationer |
| **Context** | `Kundvagn` — håller en referens till en strategi och använder den |

## Du har redan använt Strategy

`list.sort(...)` med en `Comparator`, och `Comparator.comparing(...)` i strömmar — se sista raderna i demot ovan. Sorteringsordningen *är* strategin, injicerad istället för hårdkodad.

## TL;DR

Strategy kapslar in en algoritm bakom ett gemensamt gränssnitt och gör den utbytbar genom komposition — sätt en annan implementation (eller en lambda) istället för att skriva om `Context`-klassen.
