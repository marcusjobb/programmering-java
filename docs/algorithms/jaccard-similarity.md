---
title: Jaccard-similaritet
description: "Hur lika är två kundvagnar? Två taggade artiklar? Två dokument? Jaccard-similaritet (uppkallad efter Paul Jaccard, 1901) svarar på precis den frågan med…"
parent: Algoritmer
nav_order: 50
---

# Jaccard-similaritet

Hur lika är två kundvagnar? Två taggade artiklar? Två dokument? Jaccard-similaritet (uppkallad efter Paul Jaccard, 1901) svarar på precis den frågan med ett enda tal mellan 0 och 1 — och kräver ingenting mer avancerat än mängdoperationer du redan känner från [HashSet](../data-structures/hash-set.md).

## När du läst detta ska du kunna

- Förklara formeln bakom Jaccard-similaritet
- Beräkna den i Java med `Set<T>`
- Känna igen situationer där den är rätt verktyg

## Formeln

$$
J(A, B) = \frac{|A \cap B|}{|A \cup B|}
$$

I klartext: **antal gemensamma element, delat på totala antalet unika element i båda mängderna tillsammans.**

- Identiska mängder → `1.0` (100 % lika)
- Inga gemensamma element → `0.0` (0 % lika)
- Allt däremellan → en grad av likhet

## Ett exempel för hand

```
A = { äpple, banan, kiwi }
B = { banan, kiwi, mango }

Snitt (gemensamt):  { banan, kiwi }         → 2 element
Union (allt unikt):  { äpple, banan, kiwi, mango } → 4 element

J(A, B) = 2 / 4 = 0.5
```

Hälften av alla unika frukter som förekommer i någon av mängderna finns i båda.

## Implementation

```java
public static <T> double jaccardSimilarity(Set<T> a, Set<T> b) {
    Set<T> intersection = new HashSet<>(a);
    intersection.retainAll(b);   // behåller bara element som finns i BÅDA

    Set<T> union = new HashSet<>(a);
    union.addAll(b);             // alla element från båda, dubbletter räknas en gång

    if (union.isEmpty()) return 0;   // två tomma mängder — odefinierat, returnera 0

    return (double) intersection.size() / union.size();
}
```

```java
Set<String> customerA = Set.of("Skor", "Jacka", "Mössa");
Set<String> customerB = Set.of("Jacka", "Mössa", "Halsduk");

double similarity = jaccardSimilarity(customerA, customerB);
System.out.println(similarity);   // 0.5
```

`retainAll` och `addAll` är metoder på `Set` byggda exakt för det här — snitt och union i `O(n)`, istället för att jämföra varje par av element för hand. Vi kopierar mängderna först, eftersom båda metoderna *ändrar* mängden de anropas på (och `Set.of(...)` är dessutom oföränderlig och skulle kasta ett undantag).

Några kontroller som vi körde:

```text
frukterna ovan                → 0.5
samma mängd mot sig själv     → 1.0
{a} mot {b}                   → 0.0
två tomma mängder             → 0.0
```

## Var det används

| Domän | Användning |
|---|---|
| Rekommendationssystem | "Kunder som köpte X köpte också Y" — jämför köpta produktmängder mellan kunder |
| Dubblettdetektering | Hitta nära-identiska dokument eller produktposter genom att jämföra ordmängder |
| Taggning/kategorisering | Mäta hur relaterade två artiklar är baserat på delade taggar |
| Plagiatkontroll | Jämför mängder av ord/fraser mellan texter (grov, snabb första approximation) |

## Begränsning

Jaccard bryr sig bara om **förekomst**, inte om **frekvens** eller **ordning**. "Kunden köpte 10 st Skor" och "kunden köpte 1 st Skor" räknas identiskt — bägge har bara "Skor" i sin mängd. Behöver du väga in hur *mycket* av något, är Jaccard fel verktyg; titta då på cosinus-likhet med viktade vektorer istället.

Så nu kan du räkna ut hur lika din och din kompis spellista är. Vetenskapligt!

## TL;DR

Jaccard-similaritet mäter hur lika två mängder är: gemensamma element delat på totalt unika element, ett tal mellan 0 och 1. Trivialt att implementera med `Set.retainAll`/`addAll` — och förvånansvärt användbart för enkla rekommendationer och dubblettdetektering.
