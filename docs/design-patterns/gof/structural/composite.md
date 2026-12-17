---
title: Composite
description: "Du har en trädstruktur, som ett filsystem där en mapp kan innehålla både filer och andra mappar. Du vill behandla en fil och en hel mapp på exakt samma sätt."
parent: "Strukturmönster (Structural)"
nav_order: 30
---

# Composite

## Problemet

Du har en trädstruktur, precis som ett filsystem där en mapp kan innehålla både filer och andra mappar. Du vill kunna behandla en enskild fil och en hel mapp med undermappar på **exakt samma sätt**, utan att koden behöver skilja på dem.

## Lösningen

```java
interface Graphic {
    void draw();
}

// Leaf: ett enskilt objekt, inga barn
class Circle implements Graphic {
    @Override
    public void draw() {
        System.out.println("Ritar en cirkel");
    }
}

// Composite: kan innehålla andra Graphic, inklusive andra Composite
class GraphicGroup implements Graphic {
    private final List<Graphic> children = new ArrayList<>();

    public void add(Graphic child) {
        children.add(child);
    }

    @Override
    public void draw() {
        for (var child : children) {
            child.draw();   // Fungerar likadant oavsett om child är en Circle eller en hel grupp
        }
    }
}
```

```java
var group = new GraphicGroup();
group.add(new Circle());
group.add(new Circle());

var subGroup = new GraphicGroup();
subGroup.add(new Circle());
group.add(subGroup);   // En grupp inuti en grupp, utan specialfall

group.draw();   // Ritar alla tre cirklarna, oavsett nästlingsdjup
```

Anroparen skriver `group.draw()` en gång. Den bryr sig aldrig om huruvida `group` innehåller enstaka objekt eller djupt nästlade undergrupper.

Ryska dockor, fast i kod.

## TL;DR

Composite låter enskilda objekt och sammansättningar av objekt implementera samma interface, så att kod som använder dem aldrig behöver skilja på "ett objekt" och "en hel gren av trädet".
