---
title: Prototype
description: "Vissa objekt är dyra eller krångliga att skapa från grunden. Behöver du många liknande instanser är det ofta billigare att kopiera en färdig än att bygga om."
parent: "Skapande mönster (Creational)"
nav_order: 40
---

# Prototype

## Problemet

Vissa objekt är dyra eller krångliga att skapa från grunden: mycket konfiguration, en tung initieringsprocess. Behöver du många liknande instanser är det ofta billigare att kopiera en redan konfigurerad instans än att köra hela skapandeprocessen igen.

## Lösningen

I Java är en kopieringskonstruktor det enklaste och tydligaste sättet. Basklassen kopierar sitt eget tillstånd, subklassen sitt:

```java
abstract class Shape {
    private String color = "";

    protected Shape() { }

    // Kopieringskonstruktor: tar tillståndet från originalet
    protected Shape(Shape original) {
        this.color = original.color;
    }

    public String getColor() { return color; }
    public void setColor(String color) { this.color = color; }

    public abstract Shape copy();
}

class Circle extends Shape {
    private int radius;

    Circle(String color, int radius) {
        setColor(color);
        this.radius = radius;
    }

    private Circle(Circle original) {
        super(original);
        this.radius = original.radius;
    }

    @Override
    public Circle copy() {
        return new Circle(this);
    }
}
```

```java
var original = new Circle("Röd", 10);

var copy = original.copy();
copy.setColor("Blå");

System.out.println(original.getColor());  // Röd, orörd
System.out.println(copy.getColor());      // Blå, egen kopia
```

`copy()` returnerar en ny instans med samma tillstånd som originalet, redo att justeras utan att påverka originalet.

## Inbyggt i Java: `Cloneable`

Java har en egen inbyggd version, `Cloneable` och `Object.clone()`:

```java
class Square implements Cloneable {
    String color = "";
    int side;

    @Override
    public Square clone() {
        try {
            return (Square) super.clone();   // ytlig kopia av fälten
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);     // kan inte hända, vi implementerar Cloneable
        }
    }
}
```

Det fungerar, men är krångligare: `Cloneable` är ett interface utan metoder, `clone()` är `protected` i `Object` och kastar ett kontrollerat undantag, och kopian är *ytlig*. Fälten kopieras, men ligger det en lista eller ett annat föränderligt objekt i ett fält delar original och kopia samma objekt. Det är oklart på samma sätt som C#:s `ICloneable`, och därför väljer de flesta en kopieringskonstruktor.

För oföränderliga data finns [`record`](../../../data-structures/records.md). I Java 21 har records inget `with`-uttryck, så en ändrad kopia skapas med `new`: `new Point(p.x() + 5, p.y())`.

## TL;DR

Prototype skapar nya objekt genom att kopiera en färdigkonfigurerad instans i stället för att köra hela konstruktionslogiken igen. I Java: skriv en kopieringskonstruktor och en `copy()`-metod, och använd `Cloneable` bara om du måste.
