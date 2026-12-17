---
title: Testa dig själv
author: Marcus Ackre Medina
description: "Testa dig själv i Loopar."
parent: Loopar
nav_order: 110
---

# Testa dig själv: loopar

Utan att kolla:

1. Vad är skillnaden mellan `while` och `for`?

<details>
<summary>Visa svar</summary>

`while` kör så länge ett villkor är sant, och du vet inte alltid hur många gånger i förväg. `for` används när du vet hur många varv det blir: räknaren är inbyggd i syntaxen. Välj `for` när du räknar, `while` när du väntar på ett tillstånd.

</details>

2. Hur uppstår en evig loop, och hur märker du att du råkat skapa en?

<details>
<summary>Visa svar</summary>

En evig loop uppstår när villkoret aldrig blir falskt, till exempel när räknaren inte ökar inuti `while`. Programmet hänger sig och terminalen svarar inte. Stoppa det med Ctrl+C i terminalen eller stoppknappen i din IDE.

</details>

3. När passar `for (Typ x : samling)` bättre än en vanlig `for`-loop?

<details>
<summary>Visa svar</summary>

Den förenklade loopen (kallas ofta foreach) passar när du bara behöver läsa varje element i ordning och inte behöver indexet. Koden blir enklare och du kan inte råka skriva fel index. En vanlig `for` behövs om du vill ändra elementen på plats, hoppa bakåt eller behöver indexet. Ändrar du själva samlingen under en foreach får du `ConcurrentModificationException`.

</details>

4. Vilka är de tre delarna i en `for`-loop?

<details>
<summary>Visa svar</summary>

```java
for (int i = 0; i < 10; i++)
//   [1]        [2]     [3]
```

1. **Initiering**: körs en gång innan loopen startar (`int i = 0`)
2. **Villkor**: kontrolleras innan varje iteration (`i < 10`)
3. **Steg**: körs efter varje iteration (`i++`)

</details>

5. Vad händer om loopens villkor är falskt redan från början?

<details>
<summary>Visa svar</summary>

Loopkroppen körs aldrig. Programmet hoppar direkt förbi loopen. För `while` och `for` kontrolleras villkoret *innan* första körningen. (`do-while` är undantaget: den kör minst en gång.)

</details>

6. Hur hoppar du ur en yttre loop inifrån en inre?

<details>
<summary>Visa svar</summary>

Med en namngiven loop. Sätt en etikett före den yttre loopen (`outer:`) och skriv `break outer;` inne i den inre. Då avslutas båda looparna. Se [Namngivna loopar](named-loops.md).

</details>
