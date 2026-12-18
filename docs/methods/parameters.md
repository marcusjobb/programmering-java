---
title: Parametrar
author: Marcus Ackre Medina
description: "En parameter är ett värde som skickas in till en metod. Här lär du dig parameter mot argument, hur Java klarar sig utan default-värden och namngivna argument, och att värdet alltid kopieras."
parent: Metoder
nav_order: 20
---
# Parametrar

En parameter är ett värde som skickas in till en metod. Det är metodens ingång: data den behöver för att göra sitt jobb.

## När du läst detta ska du kunna

- Förklara skillnaden mellan parameter och argument
- Skriva metoder med en eller flera parametrar
- Ersätta default-värden och namngivna argument med överlagring eller en `record`
- Förklara att Java alltid skickar en kopia av värdet

## Parameter vs argument

Dessa ord förväxlas ofta. De är nära besläktade men inte samma sak:

| Begrepp | Förklaring | Exempel |
|---------|-----------|---------|
| **Parameter** | Variabeln i metodens definition | `void greet(String name)`: `name` är parameter |
| **Argument** | Värdet som skickas in vid anrop | `greet("Anna")`: `"Anna"` är argument |

```java
//                   ↓ parameter
static void greet(String name) {
    System.out.println("Hej, " + name + "!");
}

//    ↓ argument
greet("Anna");
```

## Flera parametrar

```java
static void introduce(String name, int age) {
    System.out.println(name + " är " + age + " år.");
}

introduce("Björn", 28);
```

```text
Björn är 28 år.
```

Ordningen på argumenten vid anrop måste matcha ordningen på parametrarna, och typerna måste passa. `introduce(28, "Björn")` kompilerar inte.

## Inga default-värden i Java

I vissa språk kan en parameter ha ett standardvärde som används om argumentet utelämnas. Det kan inte Java. Lösningen är att skriva flera versioner av metoden där de kortare anropar den fullständiga, alltså [överlagring](overloading.md):

```java
static void printDivider(char symbol, int length) {
    System.out.println(String.valueOf(symbol).repeat(length));
}

static void printDivider(char symbol) {
    printDivider(symbol, 20);
}

static void printDivider() {
    printDivider('-');
}

printDivider();          // 20 stycken -
printDivider('=');       // 20 stycken =
printDivider('*', 10);   // 10 stycken *
```

```text
--------------------
====================
**********
```

Logiken ligger i den fullständiga versionen och de andra är bara bekväma ingångar.

## Inga namngivna argument heller

Java har inte heller namngivna argument, där du skriver `createUser(age: 30, name: "Clara")`. Har en metod många parametrar av samma typ är det lätt att blanda ihop dem. Ett bra sätt att få samma tydlighet är att samla parametrarna i en `record`, som du fyller i med namn på komponenterna i klartext på ett ställe:

```java
record UserRequest(String name, int age, String role) {

    // bekväm ingång med default-roll
    UserRequest(String name, int age) {
        this(name, age, "user");
    }
}

static void createUser(UserRequest request) {
    System.out.println(request.name() + ", " + request.age() + " år, roll: " + request.role());
}

createUser(new UserRequest("Clara", 30, "admin"));
createUser(new UserRequest("David", 25));
```

```text
Clara, 30 år, roll: admin
David, 25 år, roll: user
```

Nu är det omöjligt att av misstag skicka rollen där åldern ska vara, för typerna är olika och metoden har bara en parameter. Det går att göra ännu tydligare med ett byggmönster (*builder*), men det är ett ämne för [designmönstren](../design-patterns/index.md).

## Värdet kopieras: originalet påverkas inte

Java skickar **alltid** en kopia av värdet. Ändrar metoden sin parameter är det bara kopian som ändras:

```java
static void doubleIt(int number) {
    number *= 2;   // påverkar bara den lokala kopian
    System.out.println("Inuti: " + number);
}

int value = 5;
doubleIt(value);
System.out.println("Utanför: " + value);
```

```text
Inuti: 10
Utanför: 5
```

Det finns inget sätt att be Java om en referens till själva variabeln (C# har `ref` och `out` för det). Behöver metoden ge tillbaka mer än ett värde finns andra vägar, se [Returnera flera värden](out.md). Vad som händer när argumentet är ett objekt förklaras på sidan [Värde- och referenstyper](value-and-reference-types.md).

Vill du hindra dig själv från att råka skriva över en parameter kan du markera den `final`:

```java
static void greet(final String name) {
    // name = "någon annan";   // kompileringsfel: parametern är final
    System.out.println("Hej, " + name + "!");
}
```

Tänk bakform: formen är parametern, smeten du häller i är argumentet. Mumsig liknelse!

## TL;DR

| | Syntax |
|--|--------|
| En parameter | `void m(int x)` |
| Flera | `void m(int x, String y)` |
| "Default" | skriv en överlagrad version som anropar den fullständiga |
| "Namngivet" | samla parametrarna i en `record` |
| Skickas | alltid som kopia av värdet |

## Övning

🟢 Skriv metoden `static void repeat(String text, int times)` som skriver ut `text` `times` gånger på varsin rad. Skriv sedan en överlagrad `repeat(String text)` som skriver ut texten en gång genom att anropa den första. Anropa båda från `main`.

<details>
<summary>Lösningsförslag</summary>

```java
public class RepeatDemo {

    static void repeat(String text, int times) {
        for (int i = 0; i < times; i++) {
            System.out.println(text);
        }
    }

    static void repeat(String text) {
        repeat(text, 1);
    }

    public static void main(String[] args) {
        repeat("Hej");
        repeat("Tjena", 2);
    }
}
```

```text
Hej
Tjena
Tjena
```

</details>

## Nästa steg

[Värde- och referenstyper](value-and-reference-types.md), [Överlagring](overloading.md) och [Testa dig själv](test-yourself.md).
