---
title: Testa dig själv
description: "Testa dig själv i Objektorienterad programmering (OOP) i Java."
parent: Objektorienterad programmering (OOP)
nav_order: 290
---

# Testa dig själv: OOP

Utan att kolla:

1. Vad är skillnaden mellan en klass och ett objekt?

<details markdown="block">
<summary>Visa svar</summary>

En **klass** är ritningen: den beskriver hur något ska se ut och bete sig. Ett **objekt** är en konkret instans av den ritningen. `class Car { ... }` är ritningen; `var minCar = new Car();` skapar ett faktiskt objekt i minnet.

</details>

2. Vad är syftet med `private` på ett fält?

<details markdown="block">
<summary>Visa svar</summary>

`private` hindrar kod *utanför* klassen från att läsa eller ändra fältet direkt. Det är kärnan i inkapsling: klassen kontrollerar hur data ändras, till exempel via en setter med validering.

</details>

3. Varför används en konstruktor?

<details markdown="block">
<summary>Visa svar</summary>

Konstruktorn körs automatiskt när ett objekt skapas med `new`. Den ser till att objektet är i ett giltigt starttillstånd: rätt värden är satta från början, inte `null` eller `0` av misstag.

</details>

4. Vad händer om en subklass vill skriva en egen version av en metod: behöver basklassen markera metoden på något särskilt sätt?

<details markdown="block">
<summary>Visa svar</summary>

Nej. I Java är alla instansmetoder *virtuella* från början, så subklassen kan skriva över dem med samma signatur (och bör lägga till `@Override`, så kompilatorn varnar vid stavfel). Vill du *förhindra* det markerar du metoden `final`. Det är tvärtom mot C#, där basklassen måste skriva `virtual`.

</details>

5. Vad gör `super(name)` i en subklasss konstruktor?

<details markdown="block">
<summary>Visa svar</summary>

Det anropar basklassens konstruktor och skickar vidare argumentet. Utan det anropar Java basklassens parameterlösa konstruktor automatiskt, och om basklassen saknar en sådan kompilerar det inte alls.

</details>

6. Vad händer om du skapar `class Snake extends Animal` men inte skriver över `playSound()`?

<details markdown="block">
<summary>Visa svar</summary>

Ormen ärver basklassens version av `playSound()`, alltså standardbeteendet från `Animal`. Inget kompileringsfel (om metoden inte är `abstract`). Men `snake.playSound()` kör `Animal`-versionen, inte en orm-specifik.

</details>

7. Vad är skillnaden mellan override och överlagring (overloading)?

<details markdown="block">
<summary>Visa svar</summary>

**Override**: en subklass ersätter en metod från basklassen. Samma namn, samma parametrar, annan klass.

**Overloading**: samma klass har flera metoder med samma namn men *olika* parametrar. Kompilatorn väljer rätt version baserat på argumenten du skickar.

</details>

8. Vad är skillnaden mellan `final` och `sealed` på en klass?

<details markdown="block">
<summary>Visa svar</summary>

`final` förbjuder all arv från klassen. `sealed` tillåter arv, men bara av de klasser som står i `permits`-listan (eller finns i samma fil). Med `sealed` vet kompilatorn alla subtyper och kan kontrollera att en `switch` täcker alla fall.

</details>
