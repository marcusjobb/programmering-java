---
title: State
description: "Ett objekts beteende beror på dess tillstånd (ett trafikljus beter sig olika i rött, gult, grönt) — utan mönstret blir koden en enda stor switch på ett…"
parent: "Beteendemönster (Behavioral)"
nav_order: 80
---

# State

## Problemet

Ett objekts beteende beror på dess tillstånd (ett trafikljus beter sig olika i rött, gult, grönt) — utan mönstret blir koden en enda stor `switch` på ett tillstånds-fält, upprepad i varje metod som bryr sig om tillståndet.

## Lösningen

Tillstånden blir ett `sealed interface` med en `record` per tillstånd. `sealed` betyder att kompilatorn känner till alla tillstånd — ett nytt tillstånd måste anmälas i `permits`.

```java
sealed interface TrafikljusState permits RödState, GrönState, GulState {
    void byt(Trafikljus ljus);
    String färg();
}

record RödState() implements TrafikljusState {
    @Override public String färg() { return "Röd"; }
    @Override public void byt(Trafikljus ljus) { ljus.sättState(new GrönState()); }
}

record GrönState() implements TrafikljusState {
    @Override public String färg() { return "Grön"; }
    @Override public void byt(Trafikljus ljus) { ljus.sättState(new GulState()); }
}

record GulState() implements TrafikljusState {
    @Override public String färg() { return "Gul"; }
    @Override public void byt(Trafikljus ljus) { ljus.sättState(new RödState()); }
}

// Context – delegerar till sitt aktuella tillstånd, vet inget om övergångslogiken själv
class Trafikljus {
    private TrafikljusState state = new RödState();

    void sättState(TrafikljusState nytt) { state = nytt; }
    void nästaLjus() { state.byt(this); }
    String aktuellFärg() { return state.färg(); }
    TrafikljusState getState() { return state; }
}
```

```java
public class StateDemo {
    // Sealed: kompilatorn vet att det bara finns tre tillstånd, så ingen default behövs
    static String förare(TrafikljusState state) {
        return switch (state) {
            case RödState r -> "Stanna";
            case GrönState g -> "Kör";
            case GulState y -> "Gör dig redo";
        };
    }

    public static void main(String[] args) {
        var ljus = new Trafikljus();
        System.out.println(ljus.aktuellFärg());   // Röd

        ljus.nästaLjus();
        System.out.println(ljus.aktuellFärg());   // Grön
        System.out.println(förare(ljus.getState()));   // Kör
    }
}
```

Utskrift:

```text
Röd
Grön
Kör
```

Varje tillstånd vet själv vilket tillstånd som kommer härnäst — `Trafikljus` behöver aldrig en `switch` som räknar upp alla övergångar.

Metoden `förare` visar bonusen med `sealed`: en `switch` över tillstånden behöver ingen `default`, och lägger du till ett fjärde tillstånd vägrar kompilatorn bygga tills switchen hanterar det. Det är bra för en enstaka fråga utifrån. Börjar sådana switchar spridas i flera metoder är det tecknet på att beteendet hör hemma i tillståndet.

La du märke till att den stora `switch`-satsen bara... försvann?

## TL;DR

State flyttar tillståndsberoende beteende till egna typer — en per tillstånd — istället för en stor `switch` upprepad överallt objektet används. Övergångarna blir en del av varje tillstånds egen kod.
