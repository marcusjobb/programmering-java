---
title: Visitor
description: "Du har en objektstruktur (filer och mappar, olika sorters element i ett dokument) och vill lägga till nya operationer på den (beräkna total storlek…"
parent: "Beteendemönster (Behavioral)"
nav_order: 110
---

# Visitor

## Problemet

Du har en objektstruktur (filer och mappar, olika sorters element i ett dokument) och vill lägga till nya operationer på den (beräkna total storlek, exportera till XML, validera) — utan att lägga till en ny metod i *varje* klass i strukturen varje gång du behöver en ny operation.

## Lösningen

```java
import java.util.List;

sealed interface Element permits Fil, Mapp {
    void accept(Visitor visitor);
}

interface Visitor {
    void visit(Fil fil);
    void visit(Mapp mapp);
}

record Fil(String namn, int storlekKb) implements Element {
    @Override
    public void accept(Visitor visitor) { visitor.visit(this); }   // Vet bara att "besökas"
}

record Mapp(String namn, List<Element> innehåll) implements Element {
    @Override
    public void accept(Visitor visitor) { visitor.visit(this); }
}

// Den nya operationen lever HÄR – inte utspridd i Fil och Mapp
class StorleksVisitor implements Visitor {
    private int totalStorlek;

    int getTotalStorlek() { return totalStorlek; }

    @Override
    public void visit(Fil fil) { totalStorlek += fil.storlekKb(); }

    @Override
    public void visit(Mapp mapp) {
        for (Element element : mapp.innehåll()) {
            element.accept(this);   // Besök varje element i mappen rekursivt
        }
    }
}
```

```java
import java.util.List;

public class VisitorDemo {
    // Java 21: sealed + switch ger samma sak utan accept/visit
    static int storlek(Element element) {
        return switch (element) {
            case Fil fil -> fil.storlekKb();
            case Mapp mapp -> mapp.innehåll().stream().mapToInt(VisitorDemo::storlek).sum();
        };
    }

    public static void main(String[] args) {
        var rot = new Mapp("Dokument", List.of(
                new Fil("rapport.pdf", 500),
                new Fil("bild.png", 1200)));

        var visitor = new StorleksVisitor();
        rot.accept(visitor);
        System.out.println(visitor.getTotalStorlek());   // 1700

        System.out.println(storlek(rot));                // 1700
    }
}
```

Utskrift:

```text
1700
1700
```

Vill du lägga till en ny operation — t.ex. räkna antal filer — skriver du en ny `Visitor`-implementation. `Fil` och `Mapp` ändras aldrig.

## Java 21: sealed och switch

Metoden `storlek` i demot gör samma jobb utan `accept` och `visit`. Eftersom `Element` är `sealed` vet kompilatorn att det bara finns `Fil` och `Mapp`, så en `switch` med mönster kan vara komplett utan `default`. Operationen ligger fortfarande utanför elementklasserna. Ofta är det den enklaste vägen i modern Java; klassisk Visitor behövs främst när du vill ha operationer som kan bytas ut som objekt, eller när strukturen inte är `sealed`.

## Avvägningen

Visitor gör det enkelt att lägga till nya **operationer** utan att röra `Fil`/`Mapp`, men priset är motsatsen: lägger du till en ny **elementtyp** (t.ex. `Genväg`) måste du uppdatera `Visitor` och alla dess implementationer. Med `sealed` och `switch` får du i stället ett kompileringsfel på varje switch som missar den nya typen — samma pris, men kompilatorn pekar ut var. Använd Visitor när elementstrukturen är stabil men operationerna växer — inte tvärtom.

## TL;DR

Visitor flyttar en operation som annars skulle sprids ut över flera klasser till en egen klass — nya operationer blir nya Visitor-klasser istället för nya metoder i varje elementklass. Bäst när strukturen är stabil men antalet operationer växer. I Java 21 gör `sealed` + `switch` ofta samma jobb med mindre kod.
