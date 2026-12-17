---
title: Testa dig själv
author: Marcus Ackre Medina
description: "Testa dig själv i If."
parent: If
nav_order: 50
---

# Testa dig själv: if / else

Utan att kolla:

1. Vad händer om inget villkor stämmer i en `if / else if`-kedja utan `else`?

<details>
<summary>Visa svar</summary>

Inget av blocken körs. Programmet fortsätter bara på raden efter hela if-kedjan. Om du alltid vill att *något* ska hända, lägg till ett `else`-block sist.

</details>

2. Vad är skillnaden mellan `=` och `==` i Java?

<details>
<summary>Visa svar</summary>

`=` är *tilldelning*: du ger en variabel ett värde, `age = 25`. `==` är *jämförelse*: du kontrollerar om två värden är lika, `if (age == 18)`. Att blanda ihop dem är ett klassiskt nybörjarfel. I Java fångar kompilatorn det oftast, eftersom `if (age = 18)` inte är en boolean.

</details>

3. Varför ska du jämföra strängar med `equals` och inte med `==`?

<details>
<summary>Visa svar</summary>

`==` jämför om det är **samma objekt**, inte om texten är lika. `new String("hej") == "hej"` är `false`, men `"hej".equals(new String("hej"))` är `true`. Jämför alltid strängar med `equals`.

</details>

4. Vad gör `&&`, och när är ett uttryck med `&&` sant?

<details>
<summary>Visa svar</summary>

`&&` är logiskt *och*. Uttrycket är sant **bara om båda sidorna är sanna**. `if (age >= 18 && hasTicket)` kräver att båda villkoren uppfylls. Om vänstra sidan är falsk utvärderas inte den högra alls.

</details>

5. Vad är skillnaden mellan `||` och `&&`?

<details>
<summary>Visa svar</summary>

`||` är logiskt *eller*: sant om **minst ett** av villkoren är sant. `&&` är logiskt *och*: sant bara om **båda** är sanna. Exempel: `if (isMember || hasDiscountCode)` kräver bara ett av villkoren.

</details>

6. Vad händer om du glömmer `break` i en klassisk `switch`-sats?

<details>
<summary>Visa svar</summary>

Körningen faller igenom och fortsätter in i nästa `case`, utan att kontrollera dess värde. Pilsyntaxen (`case 5 ->`) har inget fall-through, så där är problemet borta.

</details>

7. Varför bör du undvika djupt nästlade if-satser?

<details>
<summary>Visa svar</summary>

Ju djupare nästling, desto svårare blir koden att läsa och felsöka. Ofta kan du bryta ut villkor till egna metoder, använda `&&`/`||` för att kombinera, eller invertera villkoret och returnera tidigt (early return).

</details>
