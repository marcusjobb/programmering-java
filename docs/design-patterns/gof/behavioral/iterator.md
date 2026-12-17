---
title: Iterator
description: "Du vill gå igenom elementen i en samling en i taget, utan att den kod som gör det behöver veta om samlingen är en array, en länkad lista eller ett träd…"
parent: "Beteendemönster (Behavioral)"
nav_order: 40
---

# Iterator

## Problemet

Du vill gå igenom elementen i en samling en i taget, utan att den kod som gör det behöver veta om samlingen är en array, en länkad lista eller ett träd bakom kulisserna.

## Lösningen — konceptet

Java har mönstret färdigt: `java.util.Iterator<T>` med `hasNext()` och `next()`, och `Iterable<T>` för "den här typen kan ge dig en iterator".

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

class BokLista implements Iterable<String> {
    private final List<String> böcker = new ArrayList<>();

    void läggTill(String bok) { böcker.add(bok); }

    @Override
    public Iterator<String> iterator() { return new BokIterator(); }

    private class BokIterator implements Iterator<String> {
        private int position = 0;

        @Override
        public boolean hasNext() { return position < böcker.size(); }

        @Override
        public String next() {
            if (!hasNext()) throw new NoSuchElementException();
            return böcker.get(position++);
        }
    }
}
```

```java
import java.util.Iterator;

public class IteratorDemo {
    public static void main(String[] args) {
        var lista = new BokLista();
        lista.läggTill("Sagan om ringen");
        lista.läggTill("Dune");

        // Så här ser det ut under huven
        Iterator<String> iterator = lista.iterator();
        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }

        // Och så här skriver du det – for-each anropar iterator() åt dig
        for (String bok : lista) {
            System.out.println("Hyllan: " + bok);
        }
    }
}
```

Utskrift:

```text
Sagan om ringen
Dune
Hyllan: Sagan om ringen
Hyllan: Dune
```

Iteratorn håller reda på var i traverseringen du befinner dig — som ett bokmärke — utan att avslöja hur `BokLista` faktiskt lagrar sina böcker internt. Byter du `ArrayList` mot något annat ändras ingenting för den som loopar.

## Du har redan använt Iterator — det heter for-each

Det här mönstret är så grundläggande i Java att det är inbyggt i språket självt:

```java
for (String bok : böcker) {
    System.out.println(bok);
}
```

For-each fungerar på precis det här mönstret: vilken typ som helst som implementerar `Iterable<T>` (en metod, `iterator()`, som returnerar en `Iterator<T>` med `hasNext()` och `next()`) kan användas i en for-each-loop. `List`, `Set`, `Map.entrySet()` — alla är `Iterable` eller ger dig en. Arrayer går också att loopa med for-each, men de är inte `Iterable`; där gör kompilatorn jobbet åt dig.

## TL;DR

Iterator ger ett standardiserat sätt att gå igenom en samlings element utan att avslöja dess interna struktur. Du har använt det här mönstret varje gång du skrivit for-each — `Iterable`/`Iterator` *är* Iterator-mönstret, inbyggt i språket.
