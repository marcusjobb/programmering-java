---
title: Lambda och funktionella gränssnitt
author: Marcus Ackre Medina
description: "Lambda-uttryck och funktionella gränssnitt i Java: Function, Predicate, Consumer, Supplier och Runnable, metodreferenser och hur streams använder dem."
parent: Metoder
nav_order: 80
---
# Lambda och funktionella gränssnitt

En lambda är en anonym funktion: en metod utan namn som du kan skicka runt som ett värde. Du har sett dem hela tiden i streams, i event-hanterare och som callbacks. Nu lär du dig hur de faktiskt fungerar. (I C# heter motsvarigheten lambda och delegater, med `Func` och `Action`. I Java är det *gränssnitt* som bär lambdan.)

## När du läst detta ska du kunna

- Skriva lambda-uttryck med `->` (pil-operatorn)
- Använda `Function`, `Predicate`, `Consumer`, `Supplier` och `Runnable`
- Förklara vad ett funktionellt gränssnitt är
- Använda metodreferenser (`String::length`)
- Förklara varför en lambda bara får läsa lokala variabler som är *effectively final*

## Vad är en lambda?

```java
// Vanlig metod
static int doubleIt(int x) {
    return x * 2;
}

// Samma sak som lambda: ingen metoddeklaration
Function<Integer, Integer> doubleIt = x -> x * 2;

System.out.println(doubleIt.apply(5));
```

```text
10
```

`->` uttalas "går till". Till vänster: parametrar. Till höger: uttrycket eller kroppen. Lägg märke till att du anropar lambdan med `.apply(...)`, inte med `doubleIt(5)`. En lambda i Java är ett *objekt* som implementerar ett gränssnitt, och metoden i gränssnittet har ett namn.

## Funktionellt gränssnitt

Ett **funktionellt gränssnitt** är ett gränssnitt med exakt **en** abstrakt metod. Då vet kompilatorn vad lambdan ska bli: implementationen av just den metoden. Du kan skriva egna:

```java
@FunctionalInterface
interface Discount {
    double apply(double price);
}

Discount tenOff = price -> price * 0.9;
System.out.println(tenOff.apply(200));
```

```text
180.0
```

`@FunctionalInterface` är frivillig men bra: kompilatorn klagar om någon senare lägger till en andra abstrakt metod. Det mesta du behöver finns redan i `java.util.function`:

| Gränssnitt | Metod | Tar | Returnerar | Exempel |
|------------|-------|-----|------------|---------|
| `Function<T, R>` | `apply` | `T` | `R` | `x -> x * 2` |
| `BiFunction<T, U, R>` | `apply` | `T`, `U` | `R` | `(a, b) -> a + b` |
| `UnaryOperator<T>` | `apply` | `T` | `T` | `String::toUpperCase` |
| `Predicate<T>` | `test` | `T` | `boolean` | `x -> x > 0` |
| `Consumer<T>` | `accept` | `T` | inget | `s -> System.out.println(s)` |
| `Supplier<T>` | `get` | inget | `T` | `() -> Math.PI` |
| `Runnable` | `run` | inget | inget | `() -> System.out.println("!")` |

## Function och Predicate: lambda som returnerar ett värde

`Function<TIn, TOut>`: första typargumentet är in, sista är ut. (Tvärtom mot C#:s `Func`, där returtypen står sist, men där finns den också med: sist.) Observera att generiska typer kräver omslagsklasser, `Integer` och inte `int`.

```java
Function<Integer, Integer> doubleIt = x -> x * 2;
Predicate<Integer> isPositive = x -> x > 0;
Function<String, Integer> length = s -> s.length();

System.out.println(doubleIt.apply(4));
System.out.println(isPositive.test(-3));
System.out.println(length.apply("hej"));
```

```text
8
false
3
```

Flera parametrar kräver parenteser, och då använder du `BiFunction`:

```java
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);

System.out.println(add.apply(3, 4));
System.out.println(repeat.apply("hej ", 3));
```

```text
7
hej hej hej 
```

## Consumer, Supplier och Runnable

`Consumer<T>` tar emot något men returnerar inget. `Supplier<T>` tar inget men ger ett värde. `Runnable` varken tar eller ger:

```java
Consumer<String> print = s -> System.out.println(s);
Consumer<Integer> inc = x -> System.out.println(x + 1);
Runnable greet = () -> System.out.println("Hej, världen!");
Supplier<Double> pi = () -> Math.PI;

print.accept("Hej!");
inc.accept(9);
greet.run();
System.out.println(pi.get());
```

```text
Hej!
10
Hej, världen!
3.141592653589793
```

## Lambdas i praktiken: skicka funktioner som argument

Det riktiga värdet är att skicka lambdas som argument:

```java
static void runTwice(Runnable action) {
    action.run();
    action.run();
}

runTwice(() -> System.out.println("Kör!"));
```

```text
Kör!
Kör!
```

```java
static <T> List<T> filter(List<T> list, Predicate<T> condition) {
    return list.stream().filter(condition).collect(Collectors.toList());
}

List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);
System.out.println(filter(numbers, x -> x % 2 == 0));
```

```text
[2, 4, 6]
```

## Streams: du använder redan lambdas

Stream-metoderna tar `Function`, `Predicate` och liknande som argument:

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

System.out.println(numbers.stream().map(x -> x * 2).toList());           // Function
System.out.println(numbers.stream().filter(x -> x > 3).toList());        // Predicate
System.out.println(numbers.stream().reduce(0, (a, b) -> a + b));         // BinaryOperator
```

```text
[2, 4, 6, 8, 10]
[4, 5]
15
```

Mer om streams finns på sidan [LINQ och Streams](../data-structures/linq-streams.md).

## Flerradslambda med kropp

Behöver lambdan mer än ett uttryck används klamrar och explicit `return`:

```java
Function<Integer, String> describe = x -> {
    if (x < 0) return "Negativt";
    if (x == 0) return "Noll";
    return "Positivt";
};

System.out.println(describe.apply(-5));
System.out.println(describe.apply(0));
System.out.println(describe.apply(7));
```

```text
Negativt
Noll
Positivt
```

## Metodreferenser

Gör lambdan bara ett anrop till en befintlig metod kan du skriva det kortare med `::`:

```java
x -> x.length()           // lambda
String::length            // metodreferens, samma sak

s -> System.out.println(s)
System.out::println       // samma sak
```

```java
List<String> names = List.of("Zoe", "Adam", "Maja");

names.stream()
        .sorted(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()))
        .forEach(System.out::println);
```

```text
Zoe
Adam
Maja
```

Läs `String::length` som "metoden `length` i `String`". Du kan också peka på dina egna metoder: `Predicate<Integer> p = MyClass::isPositive;`.

## Fånga variabler: effectively final

En lambda får läsa lokala variabler från omgivningen, men bara om de aldrig ändras efter att de fått sitt värde (*effectively final*):

```java
int bonus = 10;
Function<Integer, Integer> withBonus = x -> x + bonus;
System.out.println(withBonus.apply(5));
```

```text
15
```

Försöker du ändra en fångad variabel får du ett kompileringsfel:

```java
int count = 0;
Runnable r = () -> count++;   // error: local variables referenced from a lambda
                              // expression must be final or effectively final
```

Behöver du räkna inuti en lambda, använd ett objekt med föränderligt tillstånd (till exempel `AtomicInteger`) eller, oftare, skriv om det som en stream. I C# får en lambda ändra de fångade variablerna, och det är en vanlig källa till överraskningar. Javas strängare regel är en säkerhetsbälte.

## Kombinera funktioner

De inbyggda gränssnitten har hjälpmetoder (*default methods*, se [Utöka typer du inte äger](extension-methods.md)):

```java
Function<Integer, Integer> doubleIt = x -> x * 2;
Function<Integer, Integer> inc = x -> x + 1;

System.out.println(doubleIt.andThen(inc).apply(5));   // först *2, sedan +1
System.out.println(doubleIt.compose(inc).apply(5));   // först +1, sedan *2

Predicate<Integer> even = x -> x % 2 == 0;
System.out.println(even.negate().test(3));            // inte jämnt
```

```text
11
12
true
```

Ser `->` ut som hieroglyfer? Läs den som "blir till", så brukar det lossna.

## TL;DR

| Typ | Syntax | Anrop | Returnerar |
|-----|--------|-------|-----------|
| `Function<T, R>` | `x -> x * 2` | `.apply(x)` | Ja |
| `Predicate<T>` | `x -> x > 0` | `.test(x)` | `boolean` |
| `Consumer<T>` | `x -> System.out.println(x)` | `.accept(x)` | Nej |
| `Supplier<T>` | `() -> 42` | `.get()` | Ja |
| `Runnable` | `() -> System.out.println("!")` | `.run()` | Nej |

Lambdas är kärnan i streams, event-hantering och funktionell stil i Java. När du förstår `Function` och `Predicate` förstår du hur stream-metoderna faktiskt fungerar. Javas lambdas har inga default-parametrar och inget `static`-prefix som i C#.

## Övning

🟢 Skriv en `Predicate<String>` som är sann för strängar längre än 3 tecken, och använd den för att filtrera `List.of("ja", "nej", "kanske", "aldrig")` med en stream. Skriv ut resultatet.

<details>
<summary>Lösningsförslag</summary>

```java
import java.util.List;
import java.util.function.Predicate;

public class LongWords {

    public static void main(String[] args) {
        Predicate<String> isLong = word -> word.length() > 3;

        List<String> words = List.of("ja", "nej", "kanske", "aldrig");
        System.out.println(words.stream().filter(isLong).toList());
    }
}
```

```text
[kanske, aldrig]
```

</details>

## Nästa steg

[Utöka typer du inte äger](extension-methods.md) · [Testa dig själv](test-yourself.md)
