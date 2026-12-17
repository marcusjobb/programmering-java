---
title: Command
description: "Du vill parametrisera kod med en \"åtgärd att göra senare\" — köa den, logga den, eller kunna ångra den. Ett direkt metodanrop kan inte lagras, köas eller…"
parent: "Beteendemönster (Behavioral)"
nav_order: 20
---

# Command

## Problemet

Du vill parametrisera kod med en "åtgärd att göra senare" — köa den, logga den, eller kunna ångra den. Ett direkt metodanrop kan inte lagras, köas eller ångras i efterhand.

## Lösningen

```java
import java.util.ArrayDeque;
import java.util.Deque;

interface Command {
    void execute();
    void undo();
}

// Receiver – objektet som faktiskt utför arbetet
class Lampa {
    void slåPå() { System.out.println("Lampan är på"); }
    void slåAv() { System.out.println("Lampan är av"); }
}

// ConcreteCommand – kapslar in EN begäran som ett objekt
class TändLampaCommand implements Command {
    private final Lampa lampa;

    TändLampaCommand(Lampa lampa) { this.lampa = lampa; }

    @Override public void execute() { lampa.slåPå(); }
    @Override public void undo()    { lampa.slåAv(); }
}

// Invoker – vet bara om Command, inte om Lampa
class Fjärrkontroll {
    private final Deque<Command> historik = new ArrayDeque<>();

    void tryckPå(Command command) {
        command.execute();
        historik.push(command);
    }

    void ångraSenaste() {
        if (historik.isEmpty()) return;
        historik.pop().undo();
    }
}
```

```java
public class CommandDemo {
    public static void main(String[] args) {
        var lampa = new Lampa();
        var fjärr = new Fjärrkontroll();

        fjärr.tryckPå(new TändLampaCommand(lampa));   // Lampan är på
        fjärr.ångraSenaste();                          // Lampan är av

        // Räcker det med "gör något senare" finns Runnable
        Runnable tänd = lampa::slåPå;
        tänd.run();                                    // Lampan är på
    }
}
```

Utskrift:

```text
Lampan är på
Lampan är av
Lampan är på
```

`Fjärrkontroll` känner aldrig till `Lampa` — bara `Command`. Den kan köa kommandon, logga dem, eller ångra dem i tur och ordning, helt oberoende av vad de faktiskt gör.

## Inbyggt i Java

`Runnable` (och `Supplier<T>`, `Consumer<T>`) är lättviktiga versioner av samma idé — ett anrop paketerat som ett värde du kan skicka runt, lagra i en lista och köra senare, utan en fullständig klasshierarki. Sista raden i demot, `Runnable tänd = lampa::slåPå;`, är ett kommando utan ångra. `Command` ovan har två metoder och kan därför inte skrivas som en lambda — det är värt klassen så snart du vill kunna ångra.

Tänk beställningslappen på en restaurang: den går att köa, spara och riva.

## TL;DR

Command gör en begäran till ett objekt istället för ett direkt metodanrop — det gör den möjlig att köa, logga och ångra. `Runnable` är Javas lättviktiga motsvarighet för enklare fall.
