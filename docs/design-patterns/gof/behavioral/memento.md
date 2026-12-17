---
title: Memento
description: "Du vill kunna spara ett objekts tillstånd och återställa det senare (Ångra-funktionalitet) — men utan att exponera objektets interna fält publikt bara för…"
parent: "Beteendemönster (Behavioral)"
nav_order: 60
---

# Memento

## Problemet

Du vill kunna spara ett objekts tillstånd och återställa det senare (Ångra-funktionalitet) — men utan att exponera objektets interna fält publikt bara för att en annan klass ska kunna läsa och återställa dem. Det skulle bryta [inkapslingen](../../../oop/encapsulation.md).

## Lösningen

Tre roller: **Originator** (objektet vars tillstånd ska sparas), **Memento** (en oföränderlig ögonblicksbild), **Caretaker** (håller reda på ögonblicksbilderna, men läser aldrig deras innehåll).

I Java löser du det med en nästlad klass: `TextMemento` ligger inuti `TextEditor` och har ett `private` fält. En omgivande klass får läsa privata medlemmar i sin nästlade klass, men ingen annan — inte ens `HistorikHanterare` i samma paket.

```java
import java.util.ArrayDeque;
import java.util.Deque;

// Originator – objektet vars tillstånd ska kunna sparas och återställas
class TextEditor {
    private String text = "";

    String getText() { return text; }

    void skriv(String ny) { text += ny; }

    TextMemento sparaTillstånd() { return new TextMemento(text); }

    void återställTillstånd(TextMemento memento) { text = memento.innehåll; }

    // Memento – en oföränderlig ögonblicksbild. Fältet är private, och bara
    // den omgivande klassen TextEditor får läsa det. Ingen annan kommer åt det.
    static final class TextMemento {
        private final String innehåll;

        private TextMemento(String innehåll) { this.innehåll = innehåll; }
    }
}

// Caretaker – håller historiken, men kan aldrig läsa VAD som sparats
class HistorikHanterare {
    private final Deque<TextEditor.TextMemento> historik = new ArrayDeque<>();

    void sparaCheckpoint(TextEditor editor) { historik.push(editor.sparaTillstånd()); }

    void ångra(TextEditor editor) {
        if (!historik.isEmpty()) {
            editor.återställTillstånd(historik.pop());
        }
    }
}
```

```java
public class MementoDemo {
    public static void main(String[] args) {
        var editor = new TextEditor();
        var historik = new HistorikHanterare();

        editor.skriv("Hej");
        historik.sparaCheckpoint(editor);

        editor.skriv(" världen!");
        System.out.println(editor.getText());   // Hej världen!

        historik.ångra(editor);
        System.out.println(editor.getText());   // Hej – tillbaka till checkpointen
    }
}
```

Utskrift:

```text
Hej världen!
Hej
```

`HistorikHanterare` (Caretaker) lagrar `TextMemento`-objekt utan att kunna läsa deras `innehåll` — den skickar bara tillbaka dem till `TextEditor` (Originator), som är den enda som vet hur de ska tolkas.

## Släktskap med Command

[Command](command.md) och Memento kompletterar varandra ofta i praktiska Ångra-implementationer: Command kapslar in *vad* som gjordes och hur det görs om (`undo()`), medan Memento kapslar in *tillståndet* som ska återställas. Ett enkelt Ångra kan klara sig med bara Command; ett Ångra som kräver att återställa komplext, sammansatt tillstånd lutar sig ofta på Memento.

Spara innan bossen, ladda om när det går åt skogen. Du har använt det här mönstret i åratal.

## TL;DR

Memento sparar en ögonblicksbild av ett objekts tillstånd i ett separat, oföränderligt objekt — utan att bryta inkapslingen, eftersom bara originalobjektet vet hur innehållet ska tolkas. Grunden för Ångra/Gör om-funktionalitet.
