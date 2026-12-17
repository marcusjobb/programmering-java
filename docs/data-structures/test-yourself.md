---
title: Testa dig själv
description: "Testa dig själv i Datastrukturer: frågor om arrayer, listor, kartor och enum i Java."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 180
---

# Testa dig själv: Datastrukturer

Utan att kolla:

1. Vad är skillnaden mellan en array och en `ArrayList<E>`?

<details>
<summary>Visa svar</summary>

En **array** har fast storlek. Du bestämmer hur många element den rymmer när du skapar den, och det går inte att lägga till fler. En **`ArrayList<E>`** är dynamisk: den växer automatiskt när du lägger till element med `.add()`. En array kan dessutom hålla primitiva typer som `int`, medan en lista bara kan hålla objekt (`Integer`).

</details>

2. Vad är ett index, och varför börjar det på 0?

<details>
<summary>Visa svar</summary>

Ett index är positionen för ett element i arrayen eller listan. Det börjar på 0 eftersom det representerar *offset från start*: element 0 är precis i början, element 1 är ett steg bort, och så vidare. Det är så minnet adresseras internt.

</details>

3. Vad händer om du försöker komma åt index 10 i en array med 5 element?

<details>
<summary>Visa svar</summary>

Programmet kastar en `ArrayIndexOutOfBoundsException` vid körning och kraschar om du inte fångar felet. Kompilatorn ser inte felet i förväg, det syns bara när koden faktiskt körs. Samma sak gäller `get(10)` på en lista med 5 element, men där heter undantaget `IndexOutOfBoundsException`.

</details>

4. Vad är skillnaden mellan `List<String>` och `Map<String, Integer>`?

<details>
<summary>Visa svar</summary>

En `List<String>` är en ordnad samling av strängar som du kommer åt med ett numeriskt index (0, 1, 2...). En `Map<String, Integer>` är en nyckel-värde-karta: du slår upp värdet med en nyckel (till exempel `"poäng"`). Välj lista när ordning spelar roll, och karta när du vill slå upp snabbt på ett namn.

</details>

5. Varför är `enum` bättre än att använda strängar som konstanter?

<details>
<summary>Visa svar</summary>

- **Typsäkerhet:** kompilatorn ser om du skriver ett ogiltigt värde. Med strängar syns stavfelet bara vid körning.
- **Läsbarhet:** `Direction.NORR` är tydligare än `"norr"` eller `1`.
- **Autocompletion:** IDE:n listar alla giltiga värden automatiskt.
- **Switch-stöd:** ett `switch`-uttryck på ett enum ger kompileringsfel om du missar ett fall.

</details>

6. Vad händer om du skriver `List.of("a", "b").add("c")`?

<details>
<summary>Visa svar</summary>

Du får en `UnsupportedOperationException`. Listor från `List.of` är oföränderliga. Vill du kunna ändra skapar du en kopia: `new ArrayList<>(List.of("a", "b"))`.

</details>
