---
title: Observer
description: "Flera delar av ditt program behöver veta när något ändras (en ny highscore sätts, ett lager tar slut) — utan att det objekt som ändras behöver känna till…"
parent: "Beteendemönster (Behavioral)"
nav_order: 70
---

# Observer

## Problemet

Flera delar av ditt program behöver veta när något ändras (en ny highscore sätts, ett lager tar slut) — utan att det objekt som ändras behöver känna till exakt vilka som lyssnar.

## Lösningen — konceptet

```java
import java.util.ArrayList;
import java.util.List;

interface ScoreLyssnare {
    void update(int nyPoäng);
}

class ScoreBoard {
    private final List<ScoreLyssnare> lyssnare = new ArrayList<>();
    private int högstaPoäng;

    void prenumerera(ScoreLyssnare l) { lyssnare.add(l); }

    void registreraPoäng(int poäng) {
        if (poäng > högstaPoäng) {
            högstaPoäng = poäng;
            for (var l : lyssnare) {
                l.update(poäng);   // Notifiera ALLA prenumeranter
            }
        }
    }
}

class UISkärm implements ScoreLyssnare {
    @Override
    public void update(int nyPoäng) { System.out.println("Ny highscore visas: " + nyPoäng); }
}
```

## Javas inbyggda stöd — och vad du ska låta bli

Java har inget `event`-nyckelord. Det finns en klass `java.util.Observable` och ett interface `Observer`, men de är **utfasade sedan Java 9**: ingen typsäkerhet (värdet kommer som `Object`) och en design som kräver arv. Använd dem inte. Det finns två bättre vägar.

**Lambda som lyssnare.** Är lyssnaren en enda metod räcker ett funktionellt gränssnitt, till exempel `IntConsumer`:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.IntConsumer;

class ScoreBoardMedConsumer {
    private final List<IntConsumer> lyssnare = new ArrayList<>();
    private int högstaPoäng;

    void vidNyHighscore(IntConsumer l) { lyssnare.add(l); }

    void registreraPoäng(int poäng) {
        if (poäng > högstaPoäng) {
            högstaPoäng = poäng;
            lyssnare.forEach(l -> l.accept(poäng));
        }
    }
}
```

**`PropertyChangeSupport`.** Paketet `java.beans` har en färdig variant som skickar med egenskapens namn, gamla och nya värdet:

```java
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;

class ScoreBoardMedBeans {
    private final PropertyChangeSupport stöd = new PropertyChangeSupport(this);
    private int högstaPoäng;

    void addPropertyChangeListener(PropertyChangeListener l) { stöd.addPropertyChangeListener(l); }

    void registreraPoäng(int poäng) {
        if (poäng > högstaPoäng) {
            int gammal = högstaPoäng;
            högstaPoäng = poäng;
            stöd.firePropertyChange("högstaPoäng", gammal, poäng);   // gammalt och nytt värde följer med
        }
    }
}
```

```java
public class ObserverDemo {
    public static void main(String[] args) {
        // Själv gjort
        var scoreBoard = new ScoreBoard();
        scoreBoard.prenumerera(new UISkärm());
        scoreBoard.registreraPoäng(100);   // Ny highscore visas: 100

        // Med lambda
        var enklare = new ScoreBoardMedConsumer();
        enklare.vidNyHighscore(poäng -> System.out.println("Ny highscore: " + poäng));
        enklare.registreraPoäng(100);      // Ny highscore: 100

        // Med PropertyChangeSupport
        var beans = new ScoreBoardMedBeans();
        beans.addPropertyChangeListener(e ->
                System.out.println(e.getPropertyName() + ": " + e.getOldValue() + " -> " + e.getNewValue()));
        beans.registreraPoäng(100);        // högstaPoäng: 0 -> 100
        beans.registreraPoäng(50);         // ingen notis – inte en ny highscore
    }
}
```

Utskrift:

```text
Ny highscore visas: 100
Ny highscore: 100
högstaPoäng: 0 -> 100
```

Samma idé i alla tre: prenumerera, och bli notifierad när något ändras. Mer om lyssnare finns under [Händelser i Java](../../../oop/events/index.md).

Prenumerera, få en plopp när något händer. Du slipper fråga "har det hänt något?" var femte sekund.

## TL;DR

Observer skapar ett en-till-många-beroende: när ett objekt ändras notifieras alla som prenumererar, utan att objektet behöver känna till exakt vilka de är. I Java bygger du det med ett eget lyssnar-interface, en lambda eller `PropertyChangeSupport` — inte med den utfasade `java.util.Observable`.
