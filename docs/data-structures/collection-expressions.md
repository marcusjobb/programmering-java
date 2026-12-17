---
title: Samlingsuttryck
description: "Java har ingen [...]-syntax, men List.of, Set.of och Map.of ger korta sätt att skapa samlingar med innehåll."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 120
---
# Samlingsuttryck

I C# finns samlingsuttryck, `[...]`, som ett kort sätt att skapa listor och arrayer. Java har ingen sådan syntax, men sedan Java 9 finns fabriksmetoderna `List.of`, `Set.of` och `Map.of` som ger nästan samma korthet. Skillnaden är att samlingarna du får tillbaka är **oföränderliga**.

## När du läst detta ska du kunna

- Skapa listor, mängder och kartor med `List.of`, `Set.of` och `Map.of`
- Förklara vad oföränderlig betyder, och vad som händer om du försöker ändra
- Kopiera till en föränderlig samling och slå ihop samlingar
- Reservera kapacitet i förväg med `ArrayList`

## Grundläggande fabriksmetoder

```java
List<String> names = List.of("Anna", "Björn", "Clara");
int[] scores = { 10, 20, 30 };
Map<String, Integer> poang = Map.of("Anna", 87);
Set<Integer> set = Set.of(1, 2, 3);
```

Arrayer har sin egen syntax (`{ ... }`) sedan tidigare. För `List`, `Set` och `Map` använder du fabriksmetoderna. Typen härleds ur variabeln, och du slipper `new` och alla `add`-anrop.

`Map.of` tar nyckel och värde om vartannat, upp till tio par. Behöver du fler, eller vill du ha tydligare kod, använd `Map.ofEntries`:

```java
Map<String, Integer> fler = Map.ofEntries(
    Map.entry("Bella", 87),
    Map.entry("Carlos", 65));
```

## De är oföränderliga

Samlingarna från `of` går inte att ändra. Försöker du lägga till, ta bort eller byta ut något får du ett undantag:

```java
names.add("David");   // UnsupportedOperationException
```

Ytterligare tre regler som är bra att känna till:

- `Set.of(1, 2, 2)` kastar `IllegalArgumentException: duplicate element: 2`. En mängd får inte ha dubbletter, och Java vill att du ska veta om det. Likadant för dubbla nycklar i `Map.of`.
- `List.of("a", null)` kastar `NullPointerException`. Inga `null` i oföränderliga samlingar.
- Ordningen i `Set.of` och `Map.of` är inte definierad och kan skilja sig mellan körningar. Räkna aldrig med en viss ordning.

Behöver du en samling du kan ändra, gör en kopia:

```java
List<String> andras = new ArrayList<>(names);
andras.add("David");
System.out.println(andras);   // [Anna, Björn, Clara, David]
```

Och tvärtom: `List.copyOf(andras)` ger dig en oföränderlig kopia av en föränderlig lista.

## Reservera kapacitet

I C# kan du skriva `[with(capacity: 1000), ...]`. I Java reserverar du kapacitet genom att skicka den till `ArrayList`s konstruktor och sedan fylla på:

```java
List<Integer> kapacitet = new ArrayList<>(1000);
kapacitet.addAll(List.of(1, 2, 3));
System.out.println(kapacitet);   // [1, 2, 3]
```

Utan startkapacitet börjar `ArrayList` smått och växer varje gång den blir full. Vet du ungefär hur stor listan blir sparar du tid och minne genom att reservera i förväg.

## Slå ihop samlingar (spread)

Java har ingen `..`-operator. Du slår ihop med `addAll`, eller med en stream:

```java
List<Integer> first  = List.of(1, 2, 3);
List<Integer> second = List.of(4, 5, 6);

List<Integer> combined = Stream.concat(first.stream(), second.stream()).toList();
System.out.println(combined);   // [1, 2, 3, 4, 5, 6]

List<Integer> extended = new ArrayList<>();
extended.add(0);
extended.addAll(first);
extended.addAll(second);
extended.add(7);
System.out.println(extended);   // [0, 1, 2, 3, 4, 5, 6, 7]
```

`Stream.concat(...).toList()` ger en oföränderlig lista, `ArrayList` en föränderlig. Välj efter vad du ska göra med den.

## Praktiskt exempel

```java
final int expectedItems = 500;

List<String> categories = List.of("Mat", "Dryck", "Snacks");

List<String> allCategories = new ArrayList<>(expectedItems);
allCategories.addAll(categories);
allCategories.add("Övrigt");

System.out.println(allCategories.size());     // 4
System.out.println(allCategories.getLast());  // Övrigt
```

`getLast()` finns från Java 21. I äldre versioner skriver du `allCategories.get(allCategories.size() - 1)`.

Lite fler rader än i C#, men samma samling. Och du vet exakt vad som är ändringsbart.

## HashSet och dubbletter

Vill du ha en föränderlig mängd som tyst skippar dubbletter istället för att kasta undantag, skapar du en `HashSet`:

```java
Set<Integer> hs = new HashSet<>(List.of(1, 2, 3));
hs.add(2);                 // dubblett, ignoreras
System.out.println(hs);    // [1, 2, 3]
```

## TL;DR

| Syntax | Vad den gör |
|--------|-------------|
| `List.of(a, b, c)` | Oföränderlig lista |
| `Set.of(a, b, c)` | Oföränderlig mängd, kastar vid dubbletter |
| `Map.of(k1, v1, k2, v2)` | Oföränderlig karta (upp till tio par), annars `Map.ofEntries` |
| `new ArrayList<>(List.of(...))` | Föränderlig kopia |
| `new ArrayList<>(1000)` | Reserverar kapacitet |
| `Stream.concat(a.stream(), b.stream()).toList()` | Slår ihop två samlingar |

Använd `of` när innehållet är känt från början och inte ska ändras. Använd `ArrayList`, `HashSet` och `HashMap` när samlingen ska leva och förändras.
