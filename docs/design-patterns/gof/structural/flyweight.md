---
title: Flyweight
description: "Ett program som ritar 100 000 träd slösar minne om varje träd lagrar identisk data. Flyweight delar den tunga, gemensamma delen mellan alla objekt."
parent: "Strukturmönster (Structural)"
nav_order: 60
---

# Flyweight

## Problemet

Ett program som ritar en skog med 100 000 träd: skapar du ett fullständigt `Tree`-objekt per träd (namn, färg, textur, modelldata) slösas enorma mängder minne på att lagra **identisk** data om och om igen. Bara positionen (x, y) skiljer sig faktiskt åt mellan träden.

## Lösningen

```java
// Flyweight: den delade, tunga datan (samma för alla ekar till exempel)
record TreeType(String name, String color, String texture) {
    void draw(int x, int y) {
        System.out.println("Ritar " + name + " (" + color + ") vid (" + x + ", " + y + ")");
    }
}

// Factory som återanvänder befintliga TreeType-instanser
final class TreeTypeFactory {
    private static final Map<String, TreeType> cache = new HashMap<>();

    private TreeTypeFactory() { }

    static TreeType get(String name, String color, String texture) {
        var key = name + "-" + color + "-" + texture;
        return cache.computeIfAbsent(key, k -> new TreeType(name, color, texture));
    }
}

// Det lilla, unika objektet: bara positionen
record Tree(int x, int y, TreeType type) {   // type är en delad referens, inte en kopia
    void draw() {
        type.draw(x, y);
    }
}
```

```java
var trees = new ArrayList<Tree>();
for (int i = 0; i < 100_000; i++) {
    trees.add(new Tree(i, i * 2, TreeTypeFactory.get("Ek", "Grön", "Barktextur")));   // Alla delar SAMMA TreeType-instans
}
```

100 000 `Tree`-objekt, men bara **en** `TreeType`-instans i minnet. Vi kan kontrollera det genom att räkna instanser på identitet (`IdentityHashMap` jämför med `==`):

```java
var distinct = Collections.newSetFromMap(new IdentityHashMap<TreeType, Boolean>());
for (var tree : trees) {
    distinct.add(tree.type());
}
System.out.println(trees.size() + " träd, " + distinct.size() + " TreeType-instans");
// 100000 träd, 1 TreeType-instans
```

`HashMap` är inte trådsäker. Används factoryn från flera trådar behöver du `ConcurrentHashMap`.

## Inbyggt i Java

`Integer.valueOf` delar små tal mellan alla som ber om dem:

```java
System.out.println(Integer.valueOf(100) == Integer.valueOf(100));    // true
System.out.println(Integer.valueOf(1000) == Integer.valueOf(1000));  // false
```

Det är därför man aldrig jämför `Integer` med `==`. Se [Typer](../../../variables/types.md).

## TL;DR

Flyweight delar den tunga, identiska delen av data mellan många objekt i stället för att varje objekt lagrar sin egen kopia. Relevant när du har väldigt många liknande objekt och minnesanvändning faktiskt är ett problem.
