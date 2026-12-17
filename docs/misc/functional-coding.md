---
title: "Funktionell kodning"
description: "Lambdas, streams och method chaining i Java: beskriv vad som ska göras, inte hur."
parent: "Övrigt"
nav_order: 50
---

# Funktionell kodning

Java är objektorienterat i grunden, men har sedan Java 8 starkt stöd för funktionell stil. Funktionell kodning handlar om att beskriva **vad** som ska göras, inte **hur**, med lambdas, streams och method chaining. Vill du ha teorin bakom finns den i [Funktionell programmering](functional-programming.md). Här är det korta, praktiska verktygsbältet.

## När du läst detta ska du kunna

- Skriva lambda-uttryck
- Använda streams för att filtrera, transformera och aggregera samlingar
- Kedja metoder (method chaining)
- Skriva kompakta klasser med `record`
- Välja rätt funktionellt gränssnitt (`Predicate`, `Function`, `Consumer`)

## Lambda-uttryck

En lambda är en anonym funktion som du kan skicka som argument eller spara i en variabel.

```java
Predicate<Integer> isEven = n -> n % 2 == 0;

System.out.println(isEven.test(4));   // true
System.out.println(isEven.test(7));   // false
```

Utskrift:

```
true
false
```

## Streams

Med streams arbetar du deklarativt med samlingar. Metoderna kedjas direkt på listans `stream()`.

```java
var numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Imperativt (hur)
var even = new ArrayList<Integer>();
for (int t : numbers)
    if (t % 2 == 0)
        even.add(t);

// Funktionellt med streams (vad)
var evenStream = numbers.stream().filter(t -> t % 2 == 0).toList();
```

Båda ger `[2, 4, 6, 8, 10]`. Stream-varianten är kortare och lättare att läsa.

## filter: välj ut

```java
var large = numbers.stream().filter(t -> t > 3 && t < 7).toList();
System.out.println(large);
```

```
[4, 5, 6]
```

## map: transformera

`map` gör om varje element till något nytt.

```java
var names = List.of("anna", "björn", "clara");
System.out.println(names.stream().map(String::toUpperCase).toList());
```

```
[ANNA, BJÖRN, CLARA]
```

`String::toUpperCase` är en *metodreferens*, en kortform för `s -> s.toUpperCase()`.

## Aggregera: sum, count, max, min, average

```java
var nums = List.of(3, 1, 4, 1, 5, 9, 2, 6);

System.out.println(nums.stream().mapToInt(Integer::intValue).sum());      // 31
System.out.println(nums.size());                                          // 8
System.out.println(nums.stream().max(Integer::compare).get());            // 9
System.out.println(nums.stream().min(Integer::compare).get());            // 1
System.out.println(nums.stream().mapToInt(Integer::intValue).average().getAsDouble()); // 3.875
```

`mapToInt` ger en `IntStream` med färdiga `sum()` och `average()`. `max` och `min` returnerar en `Optional`, därför `get()`.

## Method chaining: kedja ihop

```java
var result = nums.stream()
    .filter(t -> t > 2)                      // filtrera
    .map(t -> t * t)                         // kvadrera
    .sorted(Comparator.reverseOrder())       // sortera störst först
    .limit(3)                                // ta de tre första
    .toList();

System.out.println(result);
```

```
[81, 36, 25]
```

## Kompakta klasser med record

I C# kan man korta ner med `=>`. I Java är motsvarigheten att låta ett `record` generera konstruktor och getters åt dig, och skriva små metoder direkt.

```java
record Circle(double radius) {
    double area() { return Math.PI * radius * radius; }
    String describe() { return "Cirkel med radie %.2f och area %.2f".formatted(radius, area()); }
}

System.out.println(new Circle(5).describe());
```

```
Cirkel med radie 5.00 och area 78.54
```

## Funktionella gränssnitt

| Typ | Beskrivning | Exempel |
|-----|-------------|---------|
| `Function<T, R>` | Tar argument, returnerar värde | `Function<String, Integer>` |
| `BiFunction<T, U, R>` | Två argument, returnerar värde | `BiFunction<Integer, Integer, Integer>` |
| `Consumer<T>` | Tar argument, returnerar inget | `Consumer<String>` |
| `Predicate<T>` | Tar argument, returnerar `boolean` | `Predicate<Integer>` |
| `Supplier<T>` | Tar inget, returnerar värde | `Supplier<LocalDate>` |

```java
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
Consumer<String> write = s -> System.out.println(s);
Predicate<Integer> positive = n -> n > 0;

write.accept(String.valueOf(add.apply(3, 4)));   // 7
System.out.println(positive.test(-5));           // false
```

Tänk på att en rad som ingen förstår inte är kortare, den är bara ihoptryckt.

## TL;DR

Funktionell kodning i Java = lambdas + streams. Deklarativt: beskriv vad du vill, inte hur. `filter` väljer ut, `map` transformerar, `sum` och `max` räknar ihop. Kedja metoder för läsbar, kompakt kod.
