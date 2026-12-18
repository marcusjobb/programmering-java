---
title: For
author: Marcus Ackre Medina
description: "for är loopen när du vet hur många varv det blir: startvärde, villkor och steg på samma rad. Här lär du dig den, och var de andra looparna bor."
parent: Loopar
nav_order: 20
---
# For

Tio rader går bra att skriva. Tusen? Nej tack.

## När du läst detta ska du kunna

- Förklara vad en loop är och varför den behövs
- Skriva en `for`-loop med startvärde, villkor och steg
- Räkna uppåt, nedåt och med större steg
- Välja mellan `for`, `foreach`, `while` och `do-while`

## TL;DR

```java
for (int i = 1; i <= 10; i++) {
    // körs 10 gånger
}
```

Använd `for` när du vet hur många varv det blir. Har du en samling: [`foreach`](foreach.md). Vet du inte antalet i förväg: [`while`](while.md) eller [`do-while`](do-while.md).

## Vad är en loop?

Tänk dig att du ska skriva ut räknetabellen för 3. Du skulle kunna skriva tio separata `System.out.println`-rader. Men vad händer när du behöver 100 rader? Eller 10 000? Att copy-pasta kod är inte programmering, det är ett tecken på att det finns ett bättre sätt.

En loop låter dig köra samma kodblock upprepade gånger, med ett variabelt värde som ändras för varje varv. Det är ett av de kraftfullaste verktygen i programmering, och du kommer använda det i nästan varje program du skriver.

## for — för ett exakt antal iterationer

`for` är byggd för situationer när du vet exakt hur många varv du vill köra. Den packar tre saker på en rad: startvärde, villkor och steg.

```java
for (initialisation; condition; iteration) {
    // Kod som ska upprepas
}
```

Här är ett exempel som skriver ut en del av räknetabellen för 3:

```java
for (int i = 1; i <= 10; i++) {
    System.out.println("3 × " + i + " = " + (3 * i));
}
```

Utskriften blir:

```text
3 × 1 = 3
3 × 2 = 6
3 × 3 = 9
...
3 × 10 = 30
```

La du märke till att allt om räknaren står på en enda rad? Start, stopp och steg. Smidigt när du vet hur många varv det blir.

De tre delarna i parentes:

| Del | Kod | Vad den gör |
|-----|-----|-------------|
| Initiering | `int i = 1` | Skapar och sätter räknarvariabeln |
| Villkor | `i <= 10` | Kontrolleras innan varje varv. Är det falskt avslutas loopen och programmet fortsätter efter den |
| Steg | `i++` | Körs efter varje varv |

`i++` är kortform för `i = i + 1`. Du kan lika gärna skriva `i += 2` om du vill hoppa varannan, eller `i--` om du räknar nedåt:

```java
for (int i = 10; i >= 0; i -= 5) {
    System.out.println(i);   // 10, 5, 0
}
```

<details>
<summary>Djupare: variabeln i utanför loopen</summary>

Variabeln `i` skapas inuti `for`-satsen och finns bara där. Den försvinner när loopen är klar. Om du behöver värdet utanför loopen, till exempel för att veta var loopen stannade, måste du deklarera variabeln före `for`:

```java
int i;
for (i = 1; i <= 10; i++) {
    System.out.println(i);
}
System.out.println("Loopen stannade vid: " + i);   // 11
```

Det är ovanligt att behöva göra så, men bra att veta. Observera att räknaren hamnar på 11: det är då villkoret `i <= 10` blir falskt.

</details>

## for och arrayer

En `for`-loop är ett bra val när du behöver indexet, till exempel för att skriva ut platsen intill värdet:

```java
String[] weekdays = { "Måndag", "Tisdag", "Onsdag", "Torsdag", "Fredag" };

for (int d = 0; d < weekdays.length; d++) {
    System.out.println(d + ": " + weekdays[d]);
}
```

```text
0: Måndag
1: Tisdag
2: Onsdag
3: Torsdag
4: Fredag
```

Villkoret är `d < weekdays.length`, inte `<=`. Index börjar på 0, så sista platsen är `length - 1`. Skriver du `<=` får du `ArrayIndexOutOfBoundsException` på sista varvet. Behöver du inte indexet är [`foreach`](foreach.md) renare.

## Jämförelsetabell — vilken loop ska du välja?

| Situation | Loop |
|-----------|------|
| Du vet hur många varv i förväg | `for` |
| Du loopar genom en samling | `foreach` |
| Du loopar tills ett villkor uppfylls | `while` |
| Du vill köra blocket minst en gång | `do-while` |

Om du är osäker: börja med `foreach` om du har en samling, annars `for`. `while` är bäst när antalet varv styrs av något som ändras under körning, till exempel användarinput eller en nätverksfråga.

Hur många gånger kan du halvera en pizza innan den är för liten att äta? Du vet inte på förhand, och det är precis då `while` är rätt verktyg.

---

**Se även:** [Introduktion till loopar](introduction.md), [While](while.md), [Do While](do-while.md), [Foreach](foreach.md) och [Evig loop](eternal-loop.md).
