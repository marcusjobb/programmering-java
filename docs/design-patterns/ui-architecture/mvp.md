---
title: "MVP"
description: "Model-View-Presenter: en dum vy bakom ett interface och en presenter som går att enhetstesta — diagram, mappstruktur, Java-exempel och tester."
parent: "UI-arkitektur"
nav_order: 30
---

# MVP — dum vy, testbar presenter

> **Bygger på:** [MVC](mvc.md) — men i många skrivbordsbibliotek tar kontrollerna själva emot input, och logik som bor i fönsterklassen går inte att testa. Modellen `Kundvagn` som används här finns i [översikten](index.md#exemplet-en-kundvagn).

## När du läst detta ska du kunna

- Förklara presenterns roll och varför vyn nås via ett interface
- Testa en presenter med en falsk vy, utan att öppna ett fönster
- Skilja Passive View från Supervising Controller

## Bakgrund och idé

I skrivbordsappar tar kontrollerna själva emot musklick — det finns ingen plats för en separat Controller som fångar input. Samtidigt är logik i fönsterklassen nästan omöjlig att testa, eftersom du måste starta ett fönster. MVP (Taligent 1996) löser det genom att göra vyn **dum** och flytta all logik till en **Presenter**.

```mermaid
graph LR
    U((Användare)) -->|klick| V[View]
    V -->|vidLäggTillKlick| P[Presenter]
    P -->|anropar| M[Model]
    M -.->|vidÄndring| P
    P -->|visaVaror / visaFel| V
```

## Så läser du diagrammet

1. Användaren klickar i **vyn**. Vyn gör ingenting själv — den berättar bara för presentern att något hände.
2. **Presentern** läser det vyn innehåller, validerar och anropar **modellen**.
3. Modellen säger till att den ändrats. Notera att det är *presentern* som lyssnar, inte vyn.
4. Presentern talar om för vyn exakt vad den ska visa (`visaVaror`, `visaFel`).

Skillnaden mot MVC: **vyn och modellen pratar aldrig med varandra.** All trafik går genom presentern. Och presentern pratar med vyn via ett **interface** — det är hela tricket.

```java
import java.util.List;

// Kontraktet: allt presentern behöver från vyn. Inget fönsterbibliotek här!
public interface KundvagnVy {
    void vidLäggTillKlick(Runnable lyssnare);
    String getNyVara();
    void setNyVara(String text);
    void visaVaror(List<String> varor);
    void visaFel(String meddelande);
}
```

```java
import bok.ui.modell.Kundvagn;

public class KundvagnPresenter {
    private final KundvagnVy vy;
    private final Kundvagn modell;

    public KundvagnPresenter(KundvagnVy vy, Kundvagn modell) {
        this.vy = vy;
        this.modell = modell;

        vy.vidLäggTillKlick(this::läggTill);
        modell.vidÄndring(() -> vy.visaVaror(modell.getVaror()));
    }

    private void läggTill() {
        if (vy.getNyVara() == null || vy.getNyVara().isBlank()) {
            vy.visaFel("Skriv ett varunamn först.");
            return;
        }

        modell.läggTill(vy.getNyVara().strip());
        vy.setNyVara("");
    }
}
```

I ett riktigt fönster implementerar en Swing- eller JavaFX-klass interfacet och gör bara det — läser och skriver kontroller. Här används en vy utan fönster så att exemplet går att köra som det är: texten skrivs till konsolen och "klicket" är ett metodanrop.

```java
import java.util.List;

// En vy utan fönster: texten skrivs till konsolen och "klicket" är ett metodanrop
public class KonsolVy implements KundvagnVy {
    private Runnable läggTillLyssnare = () -> { };
    private String nyVara = "";

    public void klicka() { läggTillLyssnare.run(); }

    @Override public void vidLäggTillKlick(Runnable lyssnare) { läggTillLyssnare = lyssnare; }
    @Override public String getNyVara() { return nyVara; }
    @Override public void setNyVara(String text) { nyVara = text; }
    @Override public void visaVaror(List<String> varor) { System.out.println("[Vy] Varor: " + varor); }
    @Override public void visaFel(String meddelande) { System.out.println("[Vy] Fel: " + meddelande); }
}
```

```java
import bok.ui.modell.Kundvagn;

public class MvpDemo {
    public static void main(String[] args) {
        var vy = new KonsolVy();
        new KundvagnPresenter(vy, new Kundvagn());

        vy.klicka();               // tomt varunamn
        vy.setNyVara("mjölk");
        vy.klicka();
    }
}
```

Utskrift:

```text
[Vy] Fel: Skriv ett varunamn först.
[Vy] Varor: [mjölk]
```

Vinsten syns i testet: presentern kan testas med en låtsasvy, utan att något fönster öppnas.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import bok.ui.modell.Kundvagn;
import java.util.List;
import org.junit.jupiter.api.Test;

class FalskVy implements KundvagnVy {
    private Runnable läggTillLyssnare = () -> { };
    private String nyVara = "";
    String senasteFel;
    List<String> visadeVaror = List.of();

    void klicka() { läggTillLyssnare.run(); }

    @Override public void vidLäggTillKlick(Runnable lyssnare) { läggTillLyssnare = lyssnare; }
    @Override public String getNyVara() { return nyVara; }
    @Override public void setNyVara(String text) { nyVara = text; }
    @Override public void visaVaror(List<String> varor) { visadeVaror = varor; }
    @Override public void visaFel(String meddelande) { senasteFel = meddelande; }
}

class KundvagnPresenterTest {
    @Test
    void tomtVarunamnVisarFel() {
        var vy = new FalskVy();
        new KundvagnPresenter(vy, new Kundvagn());

        vy.klicka();

        assertEquals("Skriv ett varunamn först.", vy.senasteFel);
    }

    @Test
    void nyVaraVisasIListan() {
        var vy = new FalskVy();
        vy.setNyVara("mjölk");
        new KundvagnPresenter(vy, new Kundvagn());

        vy.klicka();

        assertEquals(List.of("mjölk"), vy.visadeVaror);
    }
}
```

## Mappstruktur

Vyn består av interface + implementation, och testerna ligger i Mavens testkatalog:

```text
kundvagn-mvp/
├── pom.xml
└── src/
    ├── main/java/se/exempel/kundvagn/
    │   ├── modell/
    │   │   └── Kundvagn.java
    │   ├── presenter/
    │   │   └── KundvagnPresenter.java
    │   ├── vy/
    │   │   ├── KundvagnVy.java        ← kontraktet
    │   │   └── KonsolVy.java          ← implementationen
    │   └── Main.java
    └── test/java/se/exempel/kundvagn/
        └── KundvagnPresenterTest.java ← testar presentern med FalskVy
```

## Passive View eller Supervising Controller

Varianten ovan kallas **Passive View**: vyn har noll logik. Fowler beskriver också **Supervising Controller**, där vyn får använda enkel databindning själv och presentern bara tar de svåra fallen.

---

← [MVC](mvc.md) · [MVVM](mvvm.md) →
