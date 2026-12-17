---
title: Testa dig själv
author: Marcus Ackre Medina
description: "Testa dig själv i Variabler."
parent: Variabler
nav_order: 350
---

# Testa dig själv: variabler och datatyper

Utan att kolla:

1. Vad är skillnaden mellan att *deklarera* och att *tilldela* en variabel?

<details>
<summary>Visa svar</summary>

**Deklarera** betyder att du skapar variabeln och berättar vilken typ den ska ha: `int age;`. **Tilldela** betyder att du ger den ett värde: `age = 25;`. Du kan göra båda på en gång: `int age = 25;`

</details>

2. Varför kan du inte lagra ett decimaltal i en `int`?

<details>
<summary>Visa svar</summary>

`int` reserverar exakt den minnesmängd som behövs för ett heltal. Decimaldelen ryms inte, och kompilatorn tillåter inte `int x = 3.5;`. Vill du ha decimaler behöver du `double` (eller `BigDecimal` för pengar). Vill du ändå trunkera kan du casta: `(int) 3.5` blir `3`.

</details>

3. Vad skrivs ut av `System.out.println("Ålder: " + 25)`?

<details>
<summary>Visa svar</summary>

`+` med en sträng på ena sidan omvandlar det andra värdet till text och limmar ihop dem. Utskriften blir: `Ålder: 25`.

</details>

4. Vad är syftet med en datatyp?

<details>
<summary>Visa svar</summary>

Datatypen talar om för kompilatorn hur mycket minne som behövs, vilka värden som är tillåtna och vilka operationer som är giltiga. En `byte` tar 1 byte och rymmer -128 till 127. Utan typer vet kompilatorn inte hur den ska hantera värdet.

</details>

5. Vad är skillnaden mellan `double` och `int`?

<details>
<summary>Visa svar</summary>

`int` lagrar heltal, till exempel `42`. `double` lagrar decimaltal med flytande punkt, till exempel `3.14`. Division med `int` trunkerar: `7 / 2 == 3`. Division med `double` ger decimaler: `7.0 / 2.0 == 3.5`.

</details>

6. Vad skriver `System.out.println(0.1 + 0.2 == 0.3)` ut, och varför?

<details>
<summary>Visa svar</summary>

`false`. `0.1` och `0.2` kan inte lagras exakt som binära flyttal, så summan blir `0.30000000000000004`. Därför använder man `BigDecimal` för pengar och jämför `double` med en tolerans.

</details>

7. Vad är skillnaden mellan `==` och `equals` på två `String`-objekt?

<details>
<summary>Visa svar</summary>

`==` jämför om det är **samma objekt** i minnet. `equals` jämför innehållet. `new String("hej") == "hej"` är `false`, men `new String("hej").equals("hej")` är `true`. Jämför alltid strängar med `equals`.

</details>
