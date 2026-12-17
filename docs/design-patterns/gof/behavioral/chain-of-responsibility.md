---
title: Chain of Responsibility
description: "Flera objekt kan hantera en begäran, men avsändaren vet inte i förväg vilket. En lång if/else if-kedja fungerar, men blir stel — att lägga till en ny…"
parent: "Beteendemönster (Behavioral)"
nav_order: 10
---

# Chain of Responsibility

## Problemet

Flera objekt kan hantera en begäran, men avsändaren vet inte i förväg vilket. En lång `if`/`else if`-kedja fungerar, men blir stel — att lägga till en ny hanterare betyder att ändra kedjan på ett ställe.

## Lösningen

```java
interface Handler {
    Handler setNext(Handler handler);
    void handle(int nivå);
}

abstract class BaseHandler implements Handler {
    private Handler next;

    @Override
    public Handler setNext(Handler handler) {
        next = handler;
        return handler;   // Möjliggör kedjning: a.setNext(b).setNext(c)
    }

    @Override
    public void handle(int nivå) {
        if (next != null) next.handle(nivå);
    }
}

class SupportHandler extends BaseHandler {
    @Override
    public void handle(int nivå) {
        if (nivå <= 1) System.out.println("Support löser ärendet");
        else super.handle(nivå);   // Kan inte hantera – skicka vidare
    }
}

class ManagerHandler extends BaseHandler {
    @Override
    public void handle(int nivå) {
        if (nivå <= 3) System.out.println("Chef löser ärendet");
        else super.handle(nivå);
    }
}
```

```java
public class KedjaDemo {
    public static void main(String[] args) {
        var support = new SupportHandler();
        var chef = new ManagerHandler();
        support.setNext(chef);

        support.handle(1);   // Support löser ärendet
        support.handle(3);   // Chef löser ärendet
        support.handle(5);   // Ingen i kedjan tar den – ingenting händer
    }
}
```

Utskrift:

```text
Support löser ärendet
Chef löser ärendet
```

Varje hanterare avgör själv: hantera det, eller skicka vidare till nästa länk i kedjan. Avsändaren skickar bara till den första länken och bryr sig inte om vem som faktiskt hanterar begäran. Nivå 5 hamnar hos ingen — kedjan tar slut tyst. Vill du slippa det lägger du en sista länk som alltid svarar ("ärendet eskalerat").

## Släktskap med länkad lista

Strukturen — varje länk känner bara till nästa — påminner om en länkad lista ([`LinkedList`](../../../data-structures/list.md) i Java). Skillnaden är att varje länk här också innehåller logik för *om* den ska hantera begäran eller skicka den vidare. Servlet-filter (`FilterChain`) i Java-webb är samma idé.

Tänk kundtjänst: "det där får du ta med min kollega". Fast här kommer du faktiskt fram.

## TL;DR

Chain of Responsibility skickar en begäran genom en kedja av hanterare där var och en avgör själv om den hanterar den eller skickar den vidare — nya hanterare läggs till utan att ändra befintliga.
