---
title: Delegater
description: "Java saknar nyckelordet delegate men har funktionella gränssnitt, lambdor och metodreferenser. Så skickar du en metod som argument."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 140
has_children: true
---
# Delegater

I C# kan du skicka en metod som argument till en annan metod med hjälp av en **delegat**. Java har inget nyckelord `delegate`, men samma idé finns: ett **funktionellt gränssnitt** (ett interface med exakt en abstrakt metod) som du fyller i med ett lambdauttryck eller en metodreferens. Den här sidan är ingången till kapitlet.

Knasigt va! Du kan skicka metoder som argument till andra metoder. Metoden vet inte vad den ska göra förrän den anropas, och den som anropar bestämmer. Hur coolt är inte det?

## När du läst detta ska du kunna

- Förklara vad ett funktionellt gränssnitt är och hur det motsvarar en delegat i C#
- Skicka en metod eller ett lambdauttryck som argument till en annan metod
- Välja rätt färdigt gränssnitt ur `java.util.function`
- Skriva ett eget funktionellt gränssnitt med `@FunctionalInterface`

## Idén

Ett interface med en enda metod räcker som "mall" för en metod:

```java
@FunctionalInterface
interface TextManipulation {
    String manipulate(String text);   // en metod som tar en String och returnerar en String
}

static String perform(String text, TextManipulation manipulation) {
    return manipulation.manipulate(text);
}

static String shout(String text) { return text.toUpperCase() + "!"; }
```

`perform` vet inte vad den ska göra med texten. Den vet bara att den får en metod som passar mallen. Du kan lämna över en metod med en **metodreferens** (`Klass::metod`) eller skriva metoden direkt som ett **lambdauttryck**:

```java
System.out.println(perform("hej", Main::shout));   // metodreferens
System.out.println(perform("hej", t -> new StringBuilder(t).reverse().toString()));   // lambda
```

```text
HEJ!
jeh
```

`@FunctionalInterface` är valfri, men den får kompilatorn att protestera om någon senare lägger till en andra abstrakt metod och därmed förstör mallen.

## Du behöver sällan skriva eget gränssnitt

Paketet `java.util.function` har färdiga gränssnitt för det mesta. Här är de vanligaste, med C#:s motsvarighet:

| Java | Metoden | Betyder | C# |
|------|---------|---------|----|
| `Function<T, R>` | `apply` | tar ett `T`, returnerar ett `R` | `Func<T, R>` |
| `BiFunction<T, U, R>` | `apply` | tar två värden, returnerar ett | `Func<T, U, R>` |
| `Consumer<T>` | `accept` | tar ett `T`, returnerar inget | `Action<T>` |
| `BiConsumer<T, U>` | `accept` | tar två värden, returnerar inget | `Action<T, U>` |
| `Supplier<T>` | `get` | tar inget, returnerar ett `T` | `Func<T>` |
| `Predicate<T>` | `test` | tar ett `T`, returnerar `boolean` | `Predicate<T>` |
| `Runnable` | `run` | tar inget, returnerar inget | `Action` |

```java
Function<String, Integer> length = String::length;
Consumer<String> print = System.out::println;
Supplier<String> greeting = () -> "Hej!";
Predicate<Integer> isEven = n -> n % 2 == 0;
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

print.accept("Ordet har " + length.apply("delegat") + " bokstäver");
print.accept(greeting.get());
System.out.println(isEven.test(4));
System.out.println(add.apply(2, 3));
```

```text
Ordet har 7 bokstäver
Hej!
true
5
```

Gränssnitten går att koppla ihop. `andThen` kör två funktioner efter varandra:

```java
Function<Integer, Integer> doubleIt = n -> n * 2;
Function<Integer, Integer> plusOne = n -> n + 1;
System.out.println(doubleIt.andThen(plusOne).apply(5));   // 11
```

## Fyra sorters metodreferenser

| Form | Exempel | Motsvarar lambdan |
|------|---------|-------------------|
| Statisk metod | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Metod på ett visst objekt | `System.out::println` | `x -> System.out.println(x)` |
| Instansmetod på första argumentet | `String::length` | `s -> s.length()` |
| Konstruktor | `ArrayList::new` | `() -> new ArrayList<>()` |

## I det här kapitlet

- [Exempel](examples.md): en räknare som får veta vad den ska räkna först när den körs
- [Övning: Textbehandling](exercise-text-processing.md): bygg en textbehandlare där metoden skickas in som argument
- [Händelser](../events/index.md): delegaten som lyssnare, och nästa steg efter det här

Verkar det abstrakt? Skriv en egen `perform`-metod och skicka in tre olika lambdor, så brukar polletten trilla ner.
