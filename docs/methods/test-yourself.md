---
title: Testa dig själv
author: Marcus Ackre Medina
description: "Kontrollfrågor om metoder i Java: void och returvärden, parametrar, värde och referens, överlagring, varargs och lambda."
parent: Metoder
nav_order: 120
---
# Testa dig själv: Metoder

Utan att kolla:

1. Vad är skillnaden mellan `void` och en metod med returvärde?

<details>
<summary>Visa svar</summary>

`void` betyder att metoden *gör* något men inte skickar tillbaka något värde. En metod med returvärde (`int`, `String`, `boolean` ...) beräknar något och skickar resultatet tillbaka med `return`.

</details>

2. Vad är skillnaden mellan en *parameter* och ett *argument*?

<details>
<summary>Visa svar</summary>

Parametern är platshållaren i metoddefinitionen (`void greet(String name)`: `name`). Argumentet är värdet du skickar vid anropet (`greet("Anna")`: `"Anna"`).

</details>

3. Varför är `main` `static`?

<details>
<summary>Visa svar</summary>

Java startar programmet innan något objekt finns. En `static`-metod tillhör klassen och kan anropas utan objekt.

</details>

4. Metoden `static void reset(int x) { x = 0; }` anropas med `reset(n)`. Vad händer med `n`?

<details>
<summary>Visa svar</summary>

Ingenting. Java skickar alltid en kopia av värdet, så bara metodens egen `x` ändras.

</details>

5. En metod får en `List<String>` och anropar `list.add("x")`. Syns ändringen hos anroparen? Och om metoden i stället skriver `list = new ArrayList<>();`?

<details>
<summary>Visa svar</summary>

`add` syns: kopian av referensen pekar på samma lista. Att peka om den lokala variabeln syns inte: anroparens variabel pekar kvar på den gamla listan.

</details>

6. Hur returnerar du två värden från en metod, när Java saknar `out`?

<details>
<summary>Visa svar</summary>

Samla dem i en `record` och returnera den. För "lyckades det?"-svar passar `Optional<T>`.

</details>

7. Kan `int f(int x)` och `double f(int x)` finnas i samma klass?

<details>
<summary>Visa svar</summary>

Nej. Returtypen ingår inte i signaturen, så det blir ett kompileringsfel.

</details>

8. Vad betyder `String... items`, och var måste den stå?

<details>
<summary>Visa svar</summary>

Varargs: anroparen skickar valfritt antal strängar, och inuti metoden är `items` en array. Den måste vara sista parametern, och det får bara finnas en.

</details>

9. Vilket gränssnitt passar för en lambda som tar en `String` och returnerar `boolean`?

<details>
<summary>Visa svar</summary>

`Predicate<String>`, anropas med `.test(...)`.

</details>

10. Varför kan en lambda inte öka en lokal variabel `count++`?

<details>
<summary>Visa svar</summary>

Fångade lokala variabler måste vara *effectively final*, alltså aldrig ändras efter tilldelningen. Använd till exempel `AtomicInteger` eller en stream.

</details>
