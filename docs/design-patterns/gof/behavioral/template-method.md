---
title: Template Method
description: "Flera algoritmer följer samma grundstruktur (t.ex. flera sorteringsalgoritmer: jämför, byt plats, upprepa) men skiljer sig i detaljer. Att kopiera hela…"
parent: "Beteendemönster (Behavioral)"
nav_order: 100
---

# Template Method

## Problemet

Flera algoritmer följer samma grundstruktur (t.ex. flera sorteringsalgoritmer: jämför, byt plats, upprepa) men skiljer sig i detaljer. Att kopiera hela strukturen för varje variant duplicerar kod som egentligen är identisk.

## Lösningen

```java
import java.util.Arrays;
import java.util.stream.Collectors;

abstract class SorteringsAlgoritm {
    // Template method – skelettet. final: ingen subklass kan skriva över det
    final void sortera(int[] data) {
        System.out.println("Startar " + namn() + "...");
        utförSortering(data);
        System.out.println("Klar: " + Arrays.stream(data)
                .mapToObj(String::valueOf)
                .collect(Collectors.joining(", ")));
    }

    protected abstract String namn();
    protected abstract void utförSortering(int[] data);   // Subklasser fyller i DETTA steget
}

class BubbleSort extends SorteringsAlgoritm {
    @Override
    protected String namn() { return "Bubble Sort"; }

    @Override
    protected void utförSortering(int[] data) {
        for (int i = 0; i < data.length - 1; i++) {
            for (int j = 0; j < data.length - i - 1; j++) {
                if (data[j] > data[j + 1]) {
                    int temp = data[j];
                    data[j] = data[j + 1];
                    data[j + 1] = temp;
                }
            }
        }
    }
}
```

```java
public class TemplateDemo {
    public static void main(String[] args) {
        SorteringsAlgoritm sortering = new BubbleSort();
        sortering.sortera(new int[] {5, 2, 8, 1});
        // Startar Bubble Sort...
        // Klar: 1, 2, 5, 8
    }
}
```

Utskrift:

```text
Startar Bubble Sort...
Klar: 1, 2, 5, 8
```

`sortera` (skelettet: skriv ut start, gör jobbet, skriv ut resultat) är gemensamt och definierat en gång i basklassen. I Java kan du markera den `final`, så ingen subklass kan skriva över skelettet av misstag. Varje ny sorteringsalgoritm behöver bara implementera `utförSortering` — loggningen runt om skrivs aldrig om.

Du har använt mönstret utan att veta det: `AbstractList` i standardbiblioteket låter dig implementera `get` och `size`, och bygger resten av listan runt dem.

## Släktskap med Strategy

Template Method och [Strategy](strategy.md) löser ett liknande problem — utbytbara algoritmer — på olika sätt. Strategy byter ut *hela* algoritmen via komposition (ett objekt som injiceras). Template Method byter ut *delar* av en algoritm via arv (en metod som överskuggas), medan resten av strukturen är gemensam och fast.

## TL;DR

Template Method lägger den gemensamma strukturen av en algoritm i en basklass, och låter subklasser fylla i bara de steg som faktiskt skiljer sig — duplicerar aldrig det som redan är gemensamt.
