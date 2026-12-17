---
title: Random
author: Marcus Ackre Medina
description: "Datorer är deterministiska, slump finns inte på riktigt. Random och ThreadLocalRandom i Java."
parent: Variabler
nav_order: 290
---
# Random

Datorer är deterministiska: de gör exakt det du säger åt dem. Slump finns inte på riktigt. Vad `Random` faktiskt gör är att beräkna en lång sekvens av tal som _ser ut_ som slump, utifrån ett startvärde (seed). I de flesta program är det precis vad du behöver.

## När du läst detta ska du kunna

- Slumpa tal med `ThreadLocalRandom` och `Random`
- Generera heltal, decimaltal och booleska värden
- Förklara vad ett seed är och varför det spelar roll
- Blanda en lista

## ThreadLocalRandom: enklast i vardagen

För enkel slump i vanliga program fungerar `ThreadLocalRandom.current()` bra. Den kräver inget eget objekt och är trådsäker.

```java
int diceRoll = ThreadLocalRandom.current().nextInt(1, 7);   // 1-6
System.out.println(diceRoll);
```

Övre gränsen **exkluderas**: `nextInt(1, 7)` ger 1 till och med 6.

## Skapa en egen instans

```java
var rng = new Random();

int whole = rng.nextInt(1, 101);      // 1-100 (övre gränsen exkluderas)
double dec = rng.nextDouble();        // 0.0 till strax under 1.0
boolean truthy = rng.nextBoolean();   // true eller false (50/50)
```

Varianten `nextInt(from, to)` finns sedan Java 17. Äldre kod skriver `rng.nextInt(100) + 1`. `nextInt(n)` ger 0 till n-1.

Några andra:

```java
rng.nextInt(10);                 // 0-9
byte[] buffer = new byte[8];
rng.nextBytes(buffer);           // fyller arrayen med slumpmässiga bytes
Math.random();                   // double 0.0 - <1.0, bekvämt men begränsat
```

Sedan Java 17 finns även gränssnittet `RandomGenerator` som `Random` och `ThreadLocalRandom` implementerar, så `RandomGenerator.getDefault()` ger dig en generator utan att du väljer klass.

## Seed: reproducerbar slump

Med ett fast seed ger `Random` alltid samma sekvens. Användbart för tester och demo.

```java
var rng1 = new Random(42);
var rng2 = new Random(42);

System.out.println(rng1.nextInt(1, 7) + " " + rng1.nextInt(1, 7) + " " + rng1.nextInt(1, 7));
System.out.println(rng2.nextInt(1, 7) + " " + rng2.nextInt(1, 7) + " " + rng2.nextInt(1, 7));
```

```text
3 4 1
3 4 1
```

Utan seed väljs ett nytt startvärde varje gång, så du får en annan sekvens varje körning. `ThreadLocalRandom` går inte att ge ett seed.

## Blanda en lista

Standardbiblioteket kan blanda åt dig:

```java
List<String> deck = new ArrayList<>(List.of("Hjärter A", "Spader K", "Ruter Q", "Klöver J"));
Collections.shuffle(deck, new Random(42));
System.out.println(deck);
```

```text
[Klöver J, Spader K, Hjärter A, Ruter Q]
```

Skickar du inte med något `Random` blandas kortleken olika varje gång. Metoden använder den kända algoritmen Fisher-Yates. Vill du skriva den själv:

```java
for (int i = deck.size() - 1; i > 0; i--) {
    int j = ThreadLocalRandom.current().nextInt(i + 1);
    Collections.swap(deck, i, j);
}
```

## Plocka ett slumpmässigt element

```java
String[] answers = {"Ja", "Nej", "Kanske", "Fråga igen"};

int index = ThreadLocalRandom.current().nextInt(answers.length);
System.out.println(answers[index]);   // Ett av de fyra svaren
```

## Fallgropar

**Skapa inte ett nytt seedat `Random` i en loop.** Samma seed ger samma första tal, varje gång:

```java
for (int i = 0; i < 3; i++) {
    System.out.print(new Random(42).nextInt(1000) + " ");
}
```

```text
130 130 130 
```

Skapa en generator och återanvänd den. Även utan seed är det onödigt att skapa ett nytt `Random` för varje tal.

**Slumpen är inte säker.** `Random` är bra för spel och simuleringar men går att förutse. För lösenord, tokens och annat där någon kan försöka gissa, använd `java.security.SecureRandom`:

```java
int secret = new SecureRandom().nextInt(10);
```

Kasta några tärningar i koden och se vad som händer. Perfekt ursäkt för att bygga ett spel.

## TL;DR

`ThreadLocalRandom.current().nextInt(min, max)` för enkel slump, övre gränsen exkluderas. Skapa en enda `Random` och återanvänd den. Sätt ett seed om du vill ha reproducerbara resultat, och använd `SecureRandom` när det gäller säkerhet.
