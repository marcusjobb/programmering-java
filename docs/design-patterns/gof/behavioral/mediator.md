---
title: Mediator
description: "Många objekt som pratar direkt med varandra (varje deltagare i en chatt känner till alla andra deltagare) skapar ett nät av beroenden — lägg till en ny…"
parent: "Beteendemönster (Behavioral)"
nav_order: 50
---

# Mediator

## Problemet

Många objekt som pratar direkt med varandra (varje deltagare i en chatt känner till alla andra deltagare) skapar ett nät av beroenden — lägg till en ny deltagare, och du måste koppla ihop den med alla befintliga.

## Lösningen

```java
import java.util.ArrayList;
import java.util.List;

interface ChatMediator {
    void skickaMeddelande(String meddelande, Användare avsändare);
}

class ChatRum implements ChatMediator {
    private final List<Användare> deltagare = new ArrayList<>();

    void läggTill(Användare användare) { deltagare.add(användare); }

    @Override
    public void skickaMeddelande(String meddelande, Användare avsändare) {
        for (var deltagare : this.deltagare) {
            if (deltagare != avsändare) {
                deltagare.taEmot(meddelande, avsändare.getNamn());
            }
        }
    }
}

class Användare {
    private final String namn;
    private final ChatMediator chatt;

    Användare(String namn, ChatMediator chatt) {
        this.namn = namn;
        this.chatt = chatt;
    }

    String getNamn() { return namn; }

    void skicka(String meddelande) { chatt.skickaMeddelande(meddelande, this); }

    void taEmot(String meddelande, String frånNamn) {
        System.out.println(namn + " tog emot från " + frånNamn + ": " + meddelande);
    }
}
```

```java
public class MediatorDemo {
    public static void main(String[] args) {
        var rum = new ChatRum();
        var anna = new Användare("Anna", rum);
        var björn = new Användare("Björn", rum);
        rum.läggTill(anna);
        rum.läggTill(björn);

        anna.skicka("Hej allihopa!");   // Björn tog emot från Anna: Hej allihopa!

        // En tredje deltagare – ingen befintlig Användare behöver ändras
        var cecilia = new Användare("Cecilia", rum);
        rum.läggTill(cecilia);

        björn.skicka("Välkommen, Cecilia!");
    }
}
```

Utskrift:

```text
Björn tog emot från Anna: Hej allihopa!
Anna tog emot från Björn: Välkommen, Cecilia!
Cecilia tog emot från Björn: Välkommen, Cecilia!
```

`Användare` känner bara till `ChatMediator` — aldrig till andra `Användare`-instanser direkt. Lägg till en tredje deltagare, och ingen befintlig `Användare`-kod behöver ändras.

Alla pratar med flygledaren, piloterna ropar inte till varandra.

## TL;DR

Mediator centraliserar kommunikationen mellan flera objekt till ett enda objekt, så att deltagarna aldrig behöver känna till (eller bero direkt på) varandra.
