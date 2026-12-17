---
title: Interpreter
description: "Du behöver tolka och utvärdera uttryck i ett litet, avgränsat eget språk — t.ex. matematiska uttryck, sökfilter eller enkla regler. Att skriva om texten…"
parent: "Beteendemönster (Behavioral)"
nav_order: 30
---

# Interpreter

## Problemet

Du behöver tolka och utvärdera uttryck i ett litet, avgränsat eget språk — t.ex. matematiska uttryck, sökfilter eller enkla regler. Att skriva om texten till en `switch`-djungel av strängjämförelser blir snabbt ohanterligt.

## Lösningen

Varje del av grammatiken blir en egen typ som vet hur den tolkar (utvärderar) sig själv. I Java passar `sealed interface` och `record` perfekt: noderna är små, oföränderliga värden, och kompilatorn vet att det bara finns tre sorter.

```java
sealed interface Uttryck permits Tal, Addition, Multiplikation {
    int utvärdera();
}

record Tal(int värde) implements Uttryck {
    @Override public int utvärdera() { return värde; }
}

record Addition(Uttryck vänster, Uttryck höger) implements Uttryck {
    @Override public int utvärdera() { return vänster.utvärdera() + höger.utvärdera(); }
}

record Multiplikation(Uttryck vänster, Uttryck höger) implements Uttryck {
    @Override public int utvärdera() { return vänster.utvärdera() * höger.utvärdera(); }
}
```

```java
public class InterpreterDemo {
    public static void main(String[] args) {
        // Representerar: (3 + 4) * 2
        Uttryck uttryck = new Multiplikation(
                new Addition(new Tal(3), new Tal(4)),
                new Tal(2));

        System.out.println(uttryck.utvärdera());   // 14
    }
}
```

Utskrift:

```text
14
```

Varje nod i trädet vet bara hur den tolkar sig själv och sina barn — hela uttrycksträdet utvärderas rekursivt utan en enda central `switch`.

## Var det används i praktiken

Att skriva en fullständig parser för hand (text → trädstruktur) är ett eget stort ämne. I praktisk Java-kod stöter du oftare på färdiga interpreter-liknande verktyg än att bygga egna:

- **Reguljära uttryck** (`java.util.regex.Pattern`) — mönstret du skriver tolkas av en inbyggd motor.
- **Egna små regelspråk** — sökfilter, prisregler eller konfiguration där noderna ovan räcker långt.

## TL;DR

Interpreter representerar ett litet språks grammatik som ett träd av objekt, där varje nod vet hur den tolkar sig själv — rekursiv utvärdering istället för en central parsning-switch. Regex-motorn bygger på samma grundidé.
