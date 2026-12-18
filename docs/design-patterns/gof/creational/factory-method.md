---
title: Factory Method
description: "Simple Factory samlar skapandet på ett ställe, men stället måste känna till alla konkreta klasser. Factory Method flyttar beslutet till subklasserna."
parent: "Skapande mönster (Creational)"
nav_order: 30
---

# Factory Method

## Problemet

[Simple Factory](index.md#innan-gof--simple-factory) samlar skapandet på ett ställe, men det stället måste fortfarande veta om *alla* konkreta klasser via sin `switch`. Factory Method flyttar i stället beslutet till subklasser: varje subklass ansvarar för att skapa sin egen typ.

## Lösningen

```java
interface Document {
    void open();
    void save();
}

class TextDocument implements Document {
    public void open() { System.out.println("Öppnar text"); }
    public void save() { System.out.println("Sparar text"); }
}

class PdfDocument implements Document {
    public void open() { System.out.println("Öppnar pdf"); }
    public void save() { System.out.println("Sparar pdf"); }
}

abstract class DocumentCreator {
    // Factory method: subklasser bestämmer VAD som skapas
    public abstract Document createDocument();

    // Gemensam logik som använder resultatet, oberoende av typ
    public void exportDocument() {
        var doc = createDocument();
        doc.open();
        doc.save();
    }
}

class TextDocumentCreator extends DocumentCreator {
    @Override
    public Document createDocument() { return new TextDocument(); }
}

class PdfDocumentCreator extends DocumentCreator {
    @Override
    public Document createDocument() { return new PdfDocument(); }
}
```

```java
DocumentCreator creator = new PdfDocumentCreator();
creator.exportDocument();   // Öppnar pdf, Sparar pdf. Vet inte att det blev en PdfDocument
```

Lägger du till en `WordDocumentCreator` senare ändrar du ingenting i `DocumentCreator` eller i befintlig klientkod, bara en ny subklass.

## Skillnad mot Simple Factory

| | Simple Factory | Factory Method |
|---|---|---|
| Nya typer kräver | Ändring i factory-klassens `switch` | En ny subklass, ingen ändring av befintlig kod |
| Flexibilitet | Lägre | Högre, följer Open/Closed-principen |

## TL;DR

Factory Method flyttar objektskapandet till en abstrakt metod som subklasser överskuggar. Ny typ betyder ny subklass, inte en ändrad `switch`.
