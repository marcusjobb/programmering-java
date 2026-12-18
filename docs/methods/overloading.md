---
title: Överlagring
author: Marcus Ackre Medina
description: "Metodöverlagring innebär flera metoder med samma namn men olika parametrar. Java väljer rätt version vid kompilering. Här ingår också konstruktorer, this/super, fällorna och skillnaden mot override."
parent: Metoder
nav_order: 40
---
# Överlagring (method overloading)

Metodöverlagring innebär att du har flera metoder med samma namn men olika parametrar. Java väljer rätt version baserat på argumenten du skickar. Du har redan använt det: `System.out.println` tar emot både text, tal och sant eller falskt utan att klaga.

## När du läst detta ska du kunna

- Skriva flera versioner av en metod med samma namn
- Förklara vad som skiljer signaturer åt
- Använda överlagring i stället för default-värden
- Skilja på överlagring (*overloading*) och `@Override`
- Förklara skillnaden mellan `this(...)` och `super(...)`

## Grundexempel

```java
class Printer {

    static void print(String message) {
        System.out.println(message);
    }

    static void print(String message, int times) {
        for (int i = 0; i < times; i++) {
            System.out.println(message);
        }
    }

    static void print(String message, boolean shout) {
        System.out.println(shout ? message.toUpperCase() + "!" : message);
    }
}
```

```java
Printer.print("Hej");          // version 1
Printer.print("Hej", 3);       // version 2
Printer.print("Hej", true);    // version 3
```

```text
Hej
Hej
Hej
Hej
HEJ!
```

Samma metodnamn, tre varianter, och Java väljer rätt automatiskt.

## Samma idé på objektmetoder

```java
class Greeting {

    String greet(String name) {
        return "Hej, " + name + "!";
    }

    String greet(String name, String title) {
        return "God dag, " + title + " " + name + "!";
    }

    String greet() {
        return "Hej på dig!";
    }
}
```

```java
Greeting g = new Greeting();
System.out.println(g.greet("Alex"));
System.out.println(g.greet("Medina", "doktor"));
System.out.println(g.greet());
```

```text
Hej, Alex!
God dag, doktor Medina!
Hej på dig!
```

## Signaturen avgör vilken som väljs

Signaturen = metodnamn + parametertyper. Returtypen räknas **inte**.

```java
class Calculator {
    static int add(int a, int b)          { return a + b; }
    static double add(double a, double b) { return a + b; }
    static int add(int a, int b, int c)   { return a + b + c; }
}
```

```java
System.out.println(Calculator.add(1, 2));        // int-versionen
System.out.println(Calculator.add(1.5, 2.5));    // double-versionen
System.out.println(Calculator.add(1, 2, 3));     // tre-parametrar-versionen
```

```text
3
4.0
6
```

## Regler

- Signaturer måste skilja sig i antal *eller* typ på parametrar
- Returtypen ensam gör dem **inte** olika, det blir ett kompileringsfel
- Ordningen av olika typer räknas: `m(int, String)` ≠ `m(String, int)`
- Parameternamnen räknas inte: `m(int a)` och `m(int b)` är samma signatur

```java
class Broken {
    // Kompileringsfel: returtyp skiljer inte signaturer
    int  compute(int x) { return x * 2; }
    void compute(int x) { }       // error: method compute(int) is already defined
}
```

## Vanligt mönster: förenklade versioner

Java har inga default-värden på parametrar (se [Parametrar](parameters.md)), så överlagring är *det* sättet att erbjuda kortare anrop. Bygg en "riktig" version och låt de enklare anropa den:

```java
class Mailer {

    static void sendEmail(String to, String subject, String body, boolean html) {
        // faktisk implementering
        System.out.println("Till " + to + ": " + subject + " (" + (html ? "html" : "text") + ") " + body);
    }

    static void sendEmail(String to, String subject, String body) {
        sendEmail(to, subject, body, false);
    }

    static void sendEmail(String to, String subject) {
        sendEmail(to, subject, "");
    }
}
```

Logiken lever på ett ställe. De kortare versionerna är bara bekväma ingångar.

## Java använder detta överallt

`System.out.println` har en överlagrad version per grundtyp, plus en för `String`, en för `char[]` och en för `Object`:

```java
System.out.println(42);        // println(int)
System.out.println(3.14);      // println(double)
System.out.println(true);      // println(boolean)
System.out.println("text");    // println(String)
```

## Fällan: vilken version väljer Java?

Java bestämmer vilken version som anropas redan **när koden kompileras**, utifrån variabelns *deklarerade* typ. Passar ingen exakt försöker kompilatorn i tur och ordning: utvidgning (`int` → `long` → `double`), boxning (`int` → `Integer`) och sist varargs. Det kan ge överraskningar:

```java
static void show(long n)    { System.out.println("long: " + n); }
static void show(double n)  { System.out.println("double: " + n); }
static void show(Integer n) { System.out.println("Integer: " + n); }

show(5);                    // int passar ingen exakt: utvidgas till long
show(5.0);                  // double
show(Integer.valueOf(5));   // Integer: exakt träff
show('a');                  // char utvidgas till long, inte till tecknet "a"
```

```text
long: 5
double: 5.0
Integer: 5
long: 97
```

Och för objekt styr den *deklarerade* typen, inte det objektet egentligen är:

```java
static void show2(Object o) { System.out.println("Object"); }
static void show2(String s) { System.out.println("String"); }

show2("text");              // String
show2((Object) "text");     // Object: samma sträng, men deklarerad som Object
```

```text
String
Object
```

Tumregel: har du överlagrade metoder som du själv måste fundera över vilken som anropas, då är de för lika. Ge dem olika namn.

## Konstruktoröverlagring: samma sak för konstruktorer

En klass kan ha **flera konstruktorer** med olika parametrar. Låt den enkla anropa den fullständiga med `this(...)`, så slipper du skriva samma initiering på två ställen:

```java
class Car {
    final String brand;
    final int doors;

    Car(String brand, int doors) {   // full konstruktor
        this.brand = brand;
        this.doors = doors;
    }

    Car(String brand) {              // förenklad: 4 dörrar som standard
        this(brand, 4);
    }
}
```

Mer om det finns på sidan [Konstruktoröverlagring](../oop/constructor-overloading.md).

## `this(...)` och `super(...)`

| | `this(...)` | `super(...)` |
|---|---|---|
| **Anropar** | Konstruktor i **samma klass** | Konstruktor i **superklassen** |
| **Används för** | Konstruktoröverlagring | Arv |

```java
class ElectricCar extends Car {
    ElectricCar(String brand) {
        super(brand, 4);   // super: superklassens konstruktor
    }
}
```

`this` = annan konstruktor i mig själv. `super` = konstruktorn hos min förälder. Arv förklaras på sidan [Arv](../oop/inheritance.md).

## `super.metod()`: bygg vidare i stället för att ersätta

Ibland vill du inte *ersätta* superklassens metod utan *utöka* den:

```java
class Animal {
    private final String name;

    Animal(String name) {
        this.name = name;
    }

    void present() {
        System.out.println("Jag heter " + name + ".");
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);
    }

    @Override
    void present() {
        super.present();                              // kör Animals version först
        System.out.println("Och jag är en hund!");    // lägg till mer
    }
}
```

```java
new Dog("Fido").present();
```

```text
Jag heter Fido.
Och jag är en hund!
```

Utan `super.present()` måste du skriva om hela presentationen i varje subklass. Med den ligger logiken på ett ställe och subklassen lägger bara till det som är specifikt.

## Överlagring är inte override

De två förväxlas ofta, men de är olika saker:

| | Överlagring (*overloading*) | Override |
|---|---|---|
| **Vad?** | Samma namn, olika parametrar | Samma signatur, ny implementation |
| **Var?** | Samma klass (eller subklass) | Subklass |
| **Annotation** | Ingen | `@Override` |
| **Väljs** | Vid kompilering, utifrån deklarerad typ | Vid körning, utifrån objektets riktiga typ |

Överlagring betyder "metoden kan ta emot olika saker". Override betyder "subklassen gör det annorlunda". Skriv alltid `@Override`: skriver du fel på parametrarna av misstag får du då ett kompileringsfel i stället för en tyst, ny överlagring. Ett vanligt exempel på override är [`toString()`](../oop/to-string.md), som alla klasser ärver från `Object`.

## TL;DR

Samma metodnamn, olika parametrar. Java väljer version vid kompilering utifrån argumentens deklarerade typer. Logiken för "det grundliga" bör ligga i en version och övriga anropar den. Returtypen ensam skiljer inte signaturer. Överlagring ≠ override.

## Övning

🟢 Skriv tre överlagrade metoder `area`: en med `double side` (kvadrat), en med `double width, double height` (rektangel) och en med `double radius, boolean isCircle` (cirkel, med `Math.PI`). Skriv ut `area(3)`, `area(2, 5)` och `area(1, true)`.

<details>
<summary>Lösningsförslag</summary>

```java
public class Shapes {

    static double area(double side) {
        return side * side;
    }

    static double area(double width, double height) {
        return width * height;
    }

    static double area(double radius, boolean isCircle) {
        return Math.PI * radius * radius;
    }

    public static void main(String[] args) {
        System.out.println(area(3));
        System.out.println(area(2, 5));
        System.out.println(area(1, true));
    }
}
```

```text
9.0
10.0
3.141592653589793
```

En bättre design är tre metoder med olika namn (`squareArea`, `rectangleArea`, `circleArea`). Den där `boolean`-parametern är bara där för att tvinga fram en egen signatur, och det är ett tecken på att överlagring inte passade här.

</details>

## Nästa steg

[Parametrar](parameters.md) · [Konstruktoröverlagring](../oop/constructor-overloading.md) · [Testa dig själv](test-yourself.md)
