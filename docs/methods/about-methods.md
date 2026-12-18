---
title: Om metoder
author: Marcus Ackre Medina
description: "En metod är ett namngivet block av kod. Du definierar den en gång och anropar den hur många gånger du vill: grunderna om void, returvärden, parametrar, namngivning och static i Java."
parent: Metoder
nav_order: 10
---
# Om metoder

Program upprepar sig. Hälsa användaren. Beräkna summan. Kontrollera om ett tal är jämnt. Utan metoder skriver du samma logik om och om igen, och varje gång du vill ändra något måste du hitta alla kopior och ändra dem en efter en.

En metod löser det. Den är ett **namngivet kodblock** som du definierar en gång och sedan anropar hur många gånger du vill. Det handlar inte bara om att spara rader. Det handlar om att ge koden en tydlig struktur där varje del har ett namn och ett ansvar.

Du har redan skrivit en metod: `main`. Nu skriver du fler.

## När du läst detta ska du kunna

- Skriva en metod med och utan returvärde
- Anropa en metod och ta emot svaret
- Förklara skillnaden mellan `void` och ett returvärde
- Skilja på parameter och argument
- Förklara skillnaden mellan `static`-metoder och objektmetoder

## Utan metod, med metod

I Java finns ingen kod utanför klasser, så metoder skrivs alltid i en klass. Här är allt i klassen `Greetings`:

```java
public class Greetings {

    static void printGreeting(String name) {
        System.out.println("Hej, " + name + "! Välkommen till kursen.");
    }

    public static void main(String[] args) {
        // Utan metod: du upprepar dig
        System.out.println("Hej, Anna! Välkommen till kursen.");
        System.out.println("Hej, Erik! Välkommen till kursen.");
        System.out.println("Hej, Sara! Välkommen till kursen.");

        // Med metod: du skriver logiken en gång
        printGreeting("Anna");
        printGreeting("Erik");
        printGreeting("Sara");
    }
}
```

```text
Hej, Anna! Välkommen till kursen.
Hej, Erik! Välkommen till kursen.
Hej, Sara! Välkommen till kursen.
Hej, Anna! Välkommen till kursen.
Hej, Erik! Välkommen till kursen.
Hej, Sara! Välkommen till kursen.
```

`printGreeting` är definierad en gång och anropas tre gånger. Vill du ändra välkomsttexten ändrar du på ett enda ställe.

## Syntax

```java
accessModifier [static] returnType name(parameters) {
    // kropp
}
```

Delarna i ett metodhuvud, så att du vet vad som är vad:

```text
static   void         printGreeting   (String name)
  |        |                |               |
Hör till  Returtyp:     Metodens        Parametrar:
klassen   returnerar    namn            indata
          inget
```

## void: gör något, ger inget tillbaka

Ibland vill du att en metod ska **göra** något (skriva ut en rad, logga ett meddelande) men inte ge dig något tillbaka. Då är returtypen `void`, som bokstavligen betyder "inget".

```java
static void printWelcome() {
    System.out.println("Välkommen!");
}

printWelcome(); // anrop, inifrån en annan metod, t.ex. main
```

```text
Välkommen!
```

Tänk på en void-metod som en **knapp**. Du trycker på den, något händer, men du får inget i handen. Därför sparar du inte heller något när du anropar den.

## Returvärde: du får ett svar

Ibland räcker det inte att metoden bara gör något. Du vill ha ett **svar**. Byt då `void` mot den typ du vill returnera (`int`, `String`, `boolean` eller vad som passar) och avsluta med `return`:

```java
static int add(int a, int b) {
    return a + b;
}

int result = add(8, 3);
System.out.println("8 + 3 = " + result);
```

```text
8 + 3 = 11
```

`return` skickar tillbaka värdet till den som anropade, och exekveringen lämnar metoden direkt: ingenting efter `return` körs. Returtypen och värdet du returnerar måste matcha. Deklarerar du `int` måste du returnera ett heltal, och kompilatorn kräver att *varje* väg genom metoden slutar i en `return`.

Tänk på en **miniräknare**. Du matar in siffror och får ett svar tillbaka. Void-metoden är skrivaren som skriver ut, metoden med returvärde är miniräknaren.

```mermaid
flowchart LR
    A["Anropet add(8, 3)"] --> B["add tar emot a=8, b=3"]
    B --> C["Beräknar: 8 + 3 = 11"]
    C --> D["return 11"]
    D --> E["result = 11 hos anroparen"]
```

Används resultatet direkt i ett villkor behöver du inte ens någon variabel:

```java
static boolean isEven(int number) {
    return number % 2 == 0;
}

int testNumber = 7;
if (isEven(testNumber)) {
    System.out.println(testNumber + " är ett jämnt tal.");
} else {
    System.out.println(testNumber + " är ett udda tal.");
}
```

```text
7 är ett udda tal.
```

Lägg märke till skillnaden i hur du anropar: en void-metod står som en egen rad, en metod med returvärde används som ett uttryck. Antingen sparar du resultatet i en variabel eller så använder du det på stället, som i `if (isEven(testNumber))`.

## Parametrar och argument

Parametrar är **indata** till metoden. De gör att samma metod kan fungera med olika värden varje gång den anropas. Du deklarerar dem inuti parenteserna, med typ och namn. Flera parametrar separeras med komma, och en metod kan också ha inga alls.

Parametrarna i metoddefinitionen är platshållare. De värden du skickar med vid anropet kallas **argument**: i `add(5, 7)` är `5` och `7` argumenten. Argumenten kopplas till parametrarna i den ordning de skrivs. Mer om det på sidan [Parametrar](parameters.md).

## Lokala variabler

Variabler som du skapar i en metod existerar bara inuti den:

```java
static void showDouble(int number) {
    int doubled = number * 2;   // lokal variabel
    System.out.println(doubled);
}

// doubled är inte tillgänglig utanför metoden
```

Anropar du `showDouble(5)` skrivs `10` ut.

## Metoder anropar metoder

En metod kan anropa andra metoder. Det är så större program byggs: små delar med tydliga namn som sätts ihop.

```java
static String greet(String name) {
    return "Hej, " + name + "!";
}

static void printGreeting(String name) {
    String message = greet(name);
    System.out.println(message);
}
```

Anropar du `printGreeting("Maria")` skrivs `Hej, Maria!` ut.

## Metodnamn och stil

Metodnamn i Java skrivs med **camelCase**, alltså första ordet med liten bokstav och varje nytt ord med stor. Välj **verb-baserade namn** som beskriver vad metoden gör:

| Prefix | Exempel | Förklaring |
|--------|---------|------------|
| `print` / `write` | `printGreeting` | Skriver ut något |
| `get` / `fetch` | `getDayName` | Hämtar eller beräknar ett värde |
| `is` / `has` | `isEven` | Kontrollerar ett villkor, returnerar `boolean` |
| `calculate` | `calculateVat` | Räknar ut ett resultat |

Ett bra metodnamn berättar vad metoden gör, inte hur. `getDayName` är tydligare än `dayLogic` eller `method1`. Och `görGrejen()` är roligt i en dag.

Java har ingen kort `=>`-form för vanliga metoder. En metod har alltid klamrar och `return`. Pilen `->` finns i Java, men den hör till [lambda](lambda.md).

## Varför metoder? DRY

Det finns en känd princip som heter **DRY**, *Don't Repeat Yourself*: samma logik ska inte finnas på mer än ett ställe. Se skillnaden.

**Innan metoder:**

```java
System.out.println("=== RAPPORT ===");
System.out.println("Projekt: Webbshop");
System.out.println("===============");

// ... 50 rader kod ...

System.out.println("=== RAPPORT ===");
System.out.println("Projekt: Mobilapp");
System.out.println("===============");
```

Nu finns rubriklayouten på två ställen. Vill du byta `===` mot `---` måste du komma ihåg att uppdatera båda, och missar du en får du inkonsekvent kod.

**Med metod:**

```java
static void writeHeader(String projectName) {
    System.out.println("=== RAPPORT ===");
    System.out.println("Projekt: " + projectName);
    System.out.println("===============");
}

// i main:
writeHeader("Webbshop");

// ... 50 rader kod ...

writeHeader("Mobilapp");
```

Layouten finns på ett enda ställe. Ändra den där och den gäller överallt.

```mermaid
flowchart LR
    subgraph Utan metod
        A1[Kod för rubrik] --> B1[... mer kod ...]
        B1 --> C1[Samma kod igen]
    end

    subgraph Med metod
        A2[writeHeader] --> B2[... mer kod ...]
        B2 --> C2[writeHeader]
        A2 -.->|definierad en gång| D2[Metoddefinition]
        C2 -.-> D2
    end
```

DRY handlar inte om att spara rader. Det handlar om att ha **ett enda ställe att ändra** när något behöver ändras.

## static och objektmetoder: vad är skillnaden?

En `static`-metod tillhör **klassen**, inte ett specifikt objekt. Du kan anropa den utan att ha skapat något objekt överhuvudtaget. Det är därför `main` är `static`: Java startar programmet innan något objekt finns.

```java
class MathTools {
    static int add(int a, int b) {
        return a + b;
    }
}

int result = MathTools.add(3, 4);   // inget new behövs
System.out.println(result);
```

```text
7
```

En **objektmetod** (utan `static`) tillhör en instans. Den har automatiskt tillgång till objektets egna data, så du behöver inte skicka in det som parameter:

```java
class Counter {
    private int value = 0;

    void increment(int step) {
        value += step;   // value tillhör det här specifika objektet
    }

    int getValue() {
        return value;
    }
}

Counter counter = new Counter();
counter.increment(5);
counter.increment(3);
System.out.println(counter.getValue());
```

```text
8
```

Fristående verktygsmetoder som `add`, `isEven` och `calculateTotal` kan vara `static`, för de behöver ingen objektdata för att göra sitt jobb. Metoderna på ett `BankAccount` (`deposit`, `withdraw`, `introduce`) är objektmetoder, för de måste veta vilket konto de arbetar med. Anropar du en objektmetod från `main` utan att ha ett objekt får du ett kompileringsfel (`non-static method cannot be referenced from a static context`): skapa först ett objekt med `new`. Mer om `static` finns på sidan [Statiska klasser och metoder](../oop/static-classes-and-methods.md).

## Samma namn, olika parametrar

Java tillåter flera metoder med samma namn om parameterlistorna skiljer sig åt. Det kallas **överlagring** (*overloading*) och du har redan använt det: `System.out.println` fungerar med text, tal och `boolean`. Läs mer på [Överlagring](overloading.md).

## TL;DR

| | Syntax |
|--|--------|
| Ingen retur | `void name() { }` |
| Med retur | `int name() { return x; }` |
| Anrop | `name();` eller `int r = name();` |
| Hör till klassen | `static int name() { ... }` |
| Hör till objektet | `int name() { ... }` i en klass |

## Övning

🟢 Skriv en metod `isOdd(int number)` som returnerar `true` för udda tal, och en void-metod `printParity(int number)` som anropar den och skriver ut `3 är udda` eller `4 är jämnt`. Anropa `printParity` med 3 och 4 från `main`.

<details>
<summary>Lösningsförslag</summary>

```java
public class Parity {

    static boolean isOdd(int number) {
        return number % 2 != 0;
    }

    static void printParity(int number) {
        System.out.println(isOdd(number) ? number + " är udda" : number + " är jämnt");
    }

    public static void main(String[] args) {
        printParity(3);
        printParity(4);
    }
}
```

```text
3 är udda
4 är jämnt
```

Har du löst det annorlunda är det helt okej: huvudsaken är att den ena metoden gör jobbet och den andra bara skriver ut.

</details>

## Nästa steg

[Parametrar](parameters.md), [Överlagring](overloading.md) och [Testa dig själv](test-yourself.md).
