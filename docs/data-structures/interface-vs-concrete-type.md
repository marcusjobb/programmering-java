---
title: "List och Map: gränssnitt vs konkret typ"
description: "ArrayList och HashMap är konkreta klasser. List och Map är kontrakten bakom dem, och valet mellan dem spelar roll i signaturer."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 110
---
# List och Map: gränssnitt vs konkret typ

[ArrayList](list.md) och [HashMap](map.md) är konkreta klasser, färdiga implementationer du skapar med `new`. Bakom dem ligger ett **gränssnitt** (interface): `List<E>` respektive `Map<K, V>`, som beskriver *vad* en samling av den typen kan göra, utan att låsa fast *hur*.

## Vad gränssnittet lovar

```java
public interface List<E> extends SequencedCollection<E> {
    E get(int index);
    E set(int index, E element);
    void add(int index, E element);
    E remove(int index);
    int indexOf(Object o);
    // ... och mer
}
```

(Förenklat: det riktiga gränssnittet har fler metoder.) `ArrayList<E>` och `LinkedList<E>` implementerar båda `List<E>`. Här har Java alltså flera riktiga implementationer att välja mellan, till skillnad från många andra språk. Poängen med gränssnittet är ändå inte att du byter hela tiden. Poängen är **vad du väljer att exponera i din egen kod**.

## Varför skriva List i en metodsignatur?

```java
// Konkret typ: anroparen MÅSTE skicka exakt en ArrayList<String>
static void skrivUt(ArrayList<String> namn) { ... }

// Gränssnitt: anroparen kan skicka VILKEN lista som helst
static void skrivUt(List<String> namn) { ... }
```

Med `List<String>` som parametertyp kan du skicka in en `ArrayList`, en `LinkedList`, resultatet av `List.of(...)`, resultatet av `Arrays.asList(...)` eller en egen klass som implementerar gränssnittet, utan att `skrivUt` bryr sig:

```java
skrivUt(new ArrayList<>(List.of("Kalle", "Pelle")));
skrivUt(new LinkedList<>(List.of("Tjalle")));
skrivUt(Arrays.asList("Anna", "Bo"));
```

Metoden lovar bara att den behöver en lista, inget mer. Det gör koden mer återanvändbar och lättare att testa: i ett test kan du skicka in en enklare eller mockad implementation istället för en riktig `ArrayList`.

Tumregeln: **acceptera det bredaste gränssnittet du faktiskt behöver, returnera den typ som ger anroparen mest användbart värde.** Behöver metoden bara gå igenom samlingen räcker `Iterable<E>` eller `Collection<E>`, ännu bredare än `List<E>`. Behöver den indexering, är `List<E>` rätt nivå.

```java
static void skrivAlla(Collection<String> c) {
    for (String s : c) System.out.print(s + " ");
}

skrivAlla(new TreeSet<>(Set.of("c", "a", "b")));   // a b c
```

## Samma idé för Map

```java
// Metoden lovar bara att den slår upp värden via nyckel, inget mer
static void skrivUtSaldo(Map<String, Double> saldo) {
    Double belopp = saldo.get("Anna");
    if (belopp != null) {
        System.out.println("Anna har " + belopp + " kr");
    }
}

skrivUtSaldo(new HashMap<>(Map.of("Anna", 120.5)));   // Anna har 120.5 kr
skrivUtSaldo(new TreeMap<>(Map.of("Anna", 99.0)));    // Anna har 99.0 kr
```

`HashMap<K, V>` implementerar `Map<K, V>` precis som `ArrayList<E>` implementerar `List<E>`. Samma resonemang gäller: en parameter typad som `Map<String, Double>` accepterar `HashMap` och andra typer som lovar samma kontrakt, till exempel `TreeMap` om du någon gång behöver nycklarna i sorterad ordning.

## Lokala variabler: skriv gränssnittet till vänster

I Java är det vanligt att deklarera variabler med gränssnittstyp även lokalt:

```java
List<String> namn = new ArrayList<>();
Map<String, Integer> poang = new HashMap<>();
```

Då är det en enda rad att byta `ArrayList` mot `LinkedList` senare. Behöver du något som bara finns på den konkreta klassen, till exempel `ensureCapacity` eller `trimToSize`, deklarerar du variabeln som den konkreta typen (eller använder `var`):

```java
ArrayList<String> konkret = new ArrayList<>();
konkret.ensureCapacity(100);
konkret.add("a");
konkret.trimToSize();
```

## Ett gränssnitt lovar inte allt

Att något är en `List` betyder inte att du får ändra den. `List.of(...)` och `Arrays.asList(...)` returnerar listor som implementerar gränssnittet, men som kastar `UnsupportedOperationException` när du försöker lägga till:

```java
List.of("x").add("y");          // UnsupportedOperationException
Arrays.asList("x").add("y");    // UnsupportedOperationException
```

Metoder som ska ändra i en lista bör därför dokumentera det. Vill du vara säker kopierar du: `new ArrayList<>(annanLista)`. Se [Samlingsuttryck](collection-expressions.md) för mer om oföränderliga samlingar.

## Konkret typ eller gränssnitt: snabbguide

| Situation | Använd |
|---|---|
| Lokal variabel | Gränssnittet (`List<E>`, `Map<K, V>`), om du inte behöver något konkret |
| Metodparameter där du bara läser | `Collection<E>` eller `Iterable<E>`: bredast möjliga löfte |
| Metodparameter där du behöver indexering | `List<E>` / `Map<K, V>` |
| Returtyp | Oftast gränssnittet (`List<E>`), så att du kan byta implementation utan att bryta anroparna |

Här skiljer sig Java och C# lite åt: i Java returnerar man normalt `List<E>`, inte `ArrayList<E>`, eftersom det är den konvention som standardbiblioteket och de flesta ramverk följer. Abstraktionen tjänar ett syfte vid signaturer, men gör ingen nytta om du bara använder samlingen själv i tre rader.

## Obligatorisk dad-joke

Varför litade `List` på alla sina implementationer?

Den brydde sig aldrig om vem som höll löftet, bara att det hölls.
