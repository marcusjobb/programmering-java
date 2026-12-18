---
title: params (varargs)
author: Marcus Ackre Medina
description: "Med varargs (int... numbers) tar en Java-metod emot hur många argument du vill, utan att anroparen behöver skapa en array. Inuti metoden är de en vanlig array."
parent: Metoder
nav_order: 70
---
# varargs: variabelt antal argument

I C# heter det `params`. I Java skriver du tre punkter efter typen: `int... numbers`. Det låter en metod ta emot hur många argument du vill utan att anroparen behöver skapa en array. Inuti metoden är de en vanlig array.

## När du läst detta ska du kunna

- Skriva en metod med varargs (`T...`)
- Anropa den med 0, 1 eller hur många argument som helst
- Förstå att varargs måste vara sista parametern
- Känna igen varargs i Javas egna metoder (`String.format`, `List.of`)

## Utan varargs: lite klumpigt

```java
static int sum(int[] numbers) {
    int total = 0;
    for (int n : numbers) {
        total += n;
    }
    return total;
}

// Anroparen måste skapa en array
System.out.println(sum(new int[] {1, 2, 3, 4}));
```

```text
10
```

## Med varargs: rent anrop

```java
static int sum(int... numbers) {
    int total = 0;
    for (int n : numbers) {
        total += n;
    }
    return total;
}

System.out.println(sum(1, 2, 3, 4));
System.out.println(sum(10, 20));
System.out.println(sum());
```

```text
10
30
0
```

`sum()` utan argument ger en tom array, alltså summan 0. Du kan fortfarande skicka en array explicit om du föredrar det:

```java
int[] values = {5, 6, 7};
System.out.println(sum(values));
```

```text
18
```

## Varargs tillsammans med vanliga parametrar

```java
static void printAll(String label, String... items) {
    System.out.println(label + ":");
    for (String item : items) {
        System.out.println("  - " + item);
    }
}

printAll("Frukter", "Äpple", "Banan", "Päron");
printAll("Tomt");
```

```text
Frukter:
  - Äpple
  - Banan
  - Päron
Tomt:
```

## Regler

- Bara en varargs-parameter per metod
- Den måste vara **sista** parametern
- Kan anropas med 0 argument
- Inuti metoden är `items` en vanlig array (`items.length`, `items[0]`, `for`-each)

## Du använder redan varargs

`String.format` och `System.out.printf` tar varargs. Så gör också `List.of` och `Arrays.asList`:

```java
System.out.println(String.format("%d + %d = %d", 3, 4, 7));
System.out.printf("%s är %d år%n", "Anna", 30);
System.out.println(List.of(1, 2, 3));
System.out.println(Arrays.asList("a", "b"));
```

```text
3 + 4 = 7
Anna är 30 år
[1, 2, 3]
[a, b]
```

Ett argument eller femton, metoden bara rycker på axlarna och tar emot. Grymt!

## Fällor

**Varargs är en array.** Skickar du en `String[]` till en `Object...` tolkar Java den som *hela* argumentlistan, inte som ett enda argument. Vill du ha den som ett argument måste du kasta den: `who((Object) arr)`.

```java
static void who(Object... xs) {
    System.out.println("längd " + xs.length);
}

String[] arr = {"a", "b"};
who(arr);             // längd 2: arrayen packas upp
who((Object) arr);    // längd 1: arrayen är ett enda argument
```

**Varargs väljs sist.** Finns både `over(int a)` och `over(int... a)` väljer Java `over(1)` till den förstnämnda, och `over(1, 2)` och `over()` till varargs-versionen. Blanda inte, det blir bara förvirrande.

**Generiska varargs ger varning.** En metod som `static <T> List<T> listOf(T... items)` får kompilatorvarningen *possible heap pollution*. Är du säker på att metoden bara läser ur arrayen kan du lägga `@SafeVarargs` på metoden (den måste då vara `static`, `final` eller `private`).

## Varargs eller en lista?

| | `String... items` | `List<String> items` |
|---|---|---|
| Anrop | `m("a", "b")` | `m(List.of("a", "b"))` |
| Bra för | Korta, fasta anrop i koden | Data som redan finns i en samling |
| Kan ändras av metoden | Ja (är en array) | Beror på listan |
| Skapas av anroparen | Automatiskt | Måste skapas |

Har du redan en lista måste du konvertera den för att skicka den till varargs (`list.toArray(new String[0])`). Då är oftast en `List`-parameter från början det bättre valet.

## TL;DR

`int... numbers`: anroparen skickar valfritt antal `int`, och inuti metoden är det en vanlig array. Varargs måste vara sista parametern och får bara finnas en gång.

## Övning

🟢 Skriv `static double average(double... values)` som returnerar medelvärdet. Vad ska den göra om inga värden skickas? Bestäm själv (kasta ett fel eller returnera 0) och skriv ut `average(1, 2, 3, 4)`.

<details>
<summary>Lösningsförslag</summary>

```java
public class AverageDemo {

    static double average(double... values) {
        if (values.length == 0) {
            throw new IllegalArgumentException("Minst ett värde krävs");
        }
        double total = 0;
        for (double v : values) {
            total += v;
        }
        return total / values.length;
    }

    public static void main(String[] args) {
        System.out.println(average(1, 2, 3, 4));
    }
}
```

```text
2.5
```

Att kasta ett fel är ärligare än att returnera 0: medelvärdet av ingenting är inte 0, det är odefinierat. Valde du 0 är det också en möjlig lösning, bara du vet varför.

</details>

## Nästa steg

[Lambda](lambda.md) · [Testa dig själv](test-yourself.md)
