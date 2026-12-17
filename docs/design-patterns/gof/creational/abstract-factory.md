---
title: Abstract Factory
description: "Factory Method skapar en produkt. Ibland behöver du skapa flera produkter som måste höra ihop, till exempel en knapp och en scrollbar som matchar samma tema."
parent: "Skapande mönster (Creational)"
nav_order: 10
---

# Abstract Factory

## Problemet

[Factory Method](factory-method.md) skapar **en** produkt. Ibland behöver du skapa flera produkter som **måste höra ihop**, till exempel en knapp och en scrollbar som båda matchar samma UI-tema. Blandar du en mörk knapp med en ljus scrollbar får du ett trasigt gränssnitt.

## Lösningen

```java
interface Button { void render(); }
interface Scrollbar { void render(); }

interface UiFactory {
    Button createButton();
    Scrollbar createScrollbar();
}

class DarkThemeFactory implements UiFactory {
    public Button createButton() { return new DarkButton(); }
    public Scrollbar createScrollbar() { return new DarkScrollbar(); }
}

class LightThemeFactory implements UiFactory {
    public Button createButton() { return new LightButton(); }
    public Scrollbar createScrollbar() { return new LightScrollbar(); }
}
```

Produkterna är små `record`-typer som skriver ut vilket tema de tillhör:

```java
record DarkButton() implements Button {
    public void render() { System.out.println("Mörk knapp"); }
}
```

`DarkScrollbar`, `LightButton` och `LightScrollbar` ser likadana ut. Så här används fabriken:

```java
UiFactory factory = darkModeEnabled ? new DarkThemeFactory() : new LightThemeFactory();

var button = factory.createButton();
var scrollbar = factory.createScrollbar();
button.render();      // Mörk knapp
scrollbar.render();   // Mörk scrollbar
// Garanterat samma tema för båda: omöjligt att blanda mörk knapp med ljus scrollbar
```

## Skillnad mot Factory Method

Factory Method ger dig **en** fabriksmetod för **en** produkttyp. Abstract Factory ger dig ett helt gränssnitt med flera skapandemetoder för en **familj** av produkter som ska fungera ihop.

## TL;DR

Abstract Factory garanterar att en grupp relaterade objekt (till exempel hela UI-temat) skapas konsekvent tillsammans. Byt hela familjen genom att byta en enda factory-instans.
