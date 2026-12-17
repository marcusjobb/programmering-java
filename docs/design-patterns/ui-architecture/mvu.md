---
title: "MVU"
description: "MVU, även kallat Elm-arkitekturen: Model, View och Update som rena funktioner — och hur det skiljer sig från Redux. Diagram, mappstruktur och Java-exempel."
parent: "UI-arkitektur"
nav_order: 70
---

# MVU — Elm-arkitekturen

> **Bygger på:** [Flux och Redux](flux-redux.md) — Redux lånade sina idéer härifrån, MVU tar dem hela vägen.

## När du läst detta ska du kunna

- Förklara Model, View och Update och hur de bildar en loop
- Förklara skillnaden mellan MVU och Redux
- Skriva en update-funktion med pattern matching

## Bakgrund och idé

Redux lånade sina bästa idéer från programmeringsspråket Elm (Evan Czaplicki, 2012). I Elm är hela programmet byggt så här, och mönstret kallas **The Elm Architecture** eller **MVU** — Model, View, Update. Det är Redux taget till sin spets: det finns inga stores, inga events och inga objekt som ändrar sig. Bara data och rena funktioner.

```mermaid
graph LR
    M[Model] -->|View-funktion| UI[UI-beskrivning]
    UI -->|användarhändelse| Msg[Meddelande]
    Msg --> U[Update-funktion]
    M --> U
    U -->|ny Model| M
```

## Så läser du diagrammet

1. **Model** är *all* state i appen, i ett enda oföränderligt värde.
2. **View** är en funktion `Model → UI`. Den returnerar en *beskrivning* av hur skärmen ska se ut; ramverket räknar ut vad som faktiskt behöver ritas om.
3. När användaren gör något skapas ett **meddelande** (som en action i Redux).
4. **Update** är en funktion `(Model, Meddelande) → ny Model`. Den nya modellen skickas till View, och cirkeln börjar om.

Skillnaden mot Redux: i Redux är storen ett objekt som komponenter prenumererar på. I MVU **är** hela programmet loopen — det finns inget att prenumerera på, och vyn är alltid en ren funktion av modellen.

I Java 21 passar språket bra: `record` för modellen, `sealed interface` för meddelandena och en `switch` med mönster (och `when`-villkor) för update.

```java
import java.util.ArrayList;
import java.util.List;

// Model: hela appens state
record Modell(List<String> varor, String inmatning) {
    Modell {
        varor = List.copyOf(varor);
    }

    Modell medInmatning(String text) { return new Modell(varor, text); }

    Modell medVara(String vara) {
        var ny = new ArrayList<>(varor);
        ny.add(vara);
        return new Modell(ny, "");
    }

    Modell utanVara(String vara) {
        var ny = new ArrayList<>(varor);
        ny.remove(vara);
        return new Modell(ny, inmatning);
    }
}

// Meddelanden: allt som kan hända
sealed interface Meddelande permits InmatningÄndrad, LäggTillKlickad, TaBortKlickad { }
record InmatningÄndrad(String text) implements Meddelande { }
record LäggTillKlickad() implements Meddelande { }
record TaBortKlickad(String vara) implements Meddelande { }

final class KundvagnApp {
    static Modell init() { return new Modell(List.of(), ""); }

    static Modell update(Modell modell, Meddelande meddelande) {
        return switch (meddelande) {
            case InmatningÄndrad m -> modell.medInmatning(m.text());
            case LäggTillKlickad k when !modell.inmatning().isBlank() -> modell.medVara(modell.inmatning().strip());
            case LäggTillKlickad k -> modell;   // tom inmatning – ignoreras
            case TaBortKlickad m -> modell.utanVara(m.vara());
        };
    }

    // En riktig MVU-vy returnerar ett UI-träd. Här räcker en sträng för att visa idén.
    static String view(Modell modell) {
        return String.format("[%-6s] Kundvagn: %s", modell.inmatning(), String.join(", ", modell.varor()));
    }
}
```

```java
import java.util.List;

public class MvuDemo {
    public static void main(String[] args) {
        var modell = KundvagnApp.init();

        List<Meddelande> händelser = List.of(
                new InmatningÄndrad("mjölk"),
                new LäggTillKlickad(),
                new LäggTillKlickad(),          // tom inmatning – ignoreras av update
                new InmatningÄndrad("bröd"),
                new LäggTillKlickad());

        for (var händelse : händelser) {
            modell = KundvagnApp.update(modell, händelse);
            System.out.println(KundvagnApp.view(modell));
        }
    }
}
```

Utskrift:

```text
[mjölk ] Kundvagn: 
[      ] Kundvagn: mjölk
[      ] Kundvagn: mjölk
[bröd  ] Kundvagn: mjölk
[      ] Kundvagn: mjölk, bröd
```

Den andra `LäggTillKlickad` (med tom inmatning) ger oförändrad modell — raden `case LäggTillKlickad k when ...` matchar inte, och nästa `case` returnerar modellen som den var. Eftersom `Meddelande` är `sealed` behövs ingen `default`, och glömmer du ett meddelande vägrar kompilatorn bygga.

I Java-världen är MVU ovanligare än i Elm; det är främst en idé att låna för att hålla state på ett ställe och uppdateringar som rena funktioner.

## Mappstruktur

MVU-appar delas ofta upp per feature, där varje feature har sina tre delar:

```text
kundvagn-mvu/
└── src/main/java/se/exempel/kundvagn/
    ├── kundvagn/
    │   ├── Modell.java          ← record
    │   ├── Meddelande.java      ← sealed interface + records
    │   └── KundvagnApp.java     ← update och view, rena funktioner
    └── Main.java                ← loopen: init → view → update → view …
```

---

← [Flux och Redux](flux-redux.md) · [Vilket ska jag välja?](index.md#vilket-ska-jag-välja) →
