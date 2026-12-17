---
title: Streams
description: "Streams är Javas sätt att filtrera, transformera och aggregera samlingar med kedjade metoder — samma idé som LINQ i C#."
parent: Datastrukturer
nav_order: 130
---
# Streams

`java.util.stream` är Javas verktyg för att jobba deklarativt med samlingar: du säger *vad* du vill ha, inte hur loopen ska se ut. Det är samma tanke som LINQ i C#, med andra metodnamn.

## När du läst detta ska du kunna

- Använda `filter`, `map`, `sorted`, `collect`, `findFirst`, `anyMatch` och `count`
- Kedja stream-metoder (method chaining)
- Förstå skillnaden mellan mellanoperationer (lazy) och slutoperationer
- Skriva streams mot egna klasser och records

## Grundläggande metoder

En stream är inte en datastruktur. Den är ett *flöde* ur en samling: `lista.stream()` startar det, några mellanoperationer formar det, och en slutoperation avslutar det.

```java
List<Integer> number = new ArrayList<>(List.of(5, 2, 8, 1, 9, 3, 7, 4, 6));
```

### filter — filtrera

```java
var large = number.stream().filter(t -> t > 5).toList();
// [8, 9, 7, 6]
```

### map — transformera

```java
var squares = number.stream().map(t -> t * t).toList();
// [25, 4, 64, 1, 81, 9, 49, 16, 36]
```

### sorted

```java
var sorted = number.stream().sorted().toList();
// [1, 2, 3, 4, 5, 6, 7, 8, 9]

var reverse = number.stream().sorted(Comparator.reverseOrder()).toList();
// [9, 8, 7, 6, 5, 4, 3, 2, 1]
```

`toList()` finns sedan Java 16 och ger en lista som inte går att ändra. Behöver du en föränderlig lista använder du `collect(Collectors.toList())`.

### Aggregat

Summa, max, min och snitt finns på de primitiva strömmarna. `mapToInt` gör om `Stream<Integer>` till en `IntStream`:

```java
System.out.println(number.stream().mapToInt(Integer::intValue).sum());      // 45
System.out.println(number.stream().mapToInt(Integer::intValue).max().getAsInt()); // 9
System.out.println(number.stream().mapToInt(Integer::intValue).min().getAsInt()); // 1
System.out.println(number.stream().mapToInt(Integer::intValue).average().getAsDouble()); // 5.0
System.out.println(number.stream().count());                                // 9
```

Max, min och snitt returnerar `OptionalInt` respektive `OptionalDouble`, för strömmen kan vara tom. Där finns inget svar att ge, och då är en `Optional` ärligare än en nolla.

### Första och sista elementet

```java
System.out.println(number.getFirst());   // 5 (Java 21)
System.out.println(number.stream().filter(t -> t > 7).findFirst().get()); // 8
System.out.println(number.getLast());    // 6 (Java 21)
System.out.println(number.stream().filter(t -> t > 100).findFirst().orElse(0)); // 0
```

`findFirst()` returnerar en `Optional`. Med `orElse` anger du själv vad som gäller när inget hittas, ungefär som `FirstOrDefault` i C#.

### anyMatch / allMatch / contains

```java
System.out.println(number.stream().anyMatch(t -> t > 8));  // true
System.out.println(number.stream().allMatch(t -> t > 0));  // true
System.out.println(number.contains(7));                    // true
```

## Streams mot egna klasser

Ett `record` passar bra som dataklass här (se [Record i Java](records.md)):

```java
record Student(String name, int grade) {}

var students = List.of(
        new Student("Anna", 5),
        new Student("Björn", 3),
        new Student("Clara", 5),
        new Student("David", 4));

// Alla med betyg 5, sorterade på namn
var topList = students.stream()
        .filter(s -> s.grade() == 5)
        .sorted(Comparator.comparing(Student::name))
        .map(Student::name)
        .toList();

topList.forEach(System.out::println);
```

### Utskrift

```
Anna
Clara
```

## groupingBy — gruppera

Gruppering görs med `collect` och `Collectors.groupingBy`. Vi lägger resultatet i en `TreeMap` så att nycklarna kommer i ordning, och skriver ut det högsta betyget först:

```java
TreeMap<Integer, List<String>> perGrade = students.stream().collect(
        Collectors.groupingBy(Student::grade, TreeMap::new,
                Collectors.mapping(Student::name, Collectors.toList())));

perGrade.descendingMap().forEach((grade, names) ->
        System.out.println("Betyg " + grade + ": " + String.join(", ", names)));
```

### Utskrift

```
Betyg 5: Anna, Clara
Betyg 4: David
Betyg 3: Björn
```

## limit och skip — paginering

```java
var page1 = students.stream().sorted(Comparator.comparing(Student::name))
        .limit(2).map(Student::name).toList();       // [Anna, Björn]
var page2 = students.stream().sorted(Comparator.comparing(Student::name))
        .skip(2).limit(2).map(Student::name).toList(); // [Clara, David]
```

## distinct

```java
var unique = List.of(1, 2, 2, 3, 3, 3).stream().distinct().toList();  // [1, 2, 3]
```

## Streams är lazy — och engångs

Mellanoperationer som `filter` och `map` körs inte förrän en slutoperation (`toList`, `count`, `findFirst`, `forEach` ...) ber om svaret. Det syns tydligt om du lägger en utskrift i dem:

```java
Stream.of("a", "b", "c")
        .filter(s -> { System.out.println("filter " + s); return true; })
        .map(s -> { System.out.println("map " + s); return s; })
        .findFirst();
```

### Utskrift

```
filter a
map a
```

Bara `a` behandlades. Så fort `findFirst` hade sitt svar slutade strömmen jobba.

Det finns en sak till som skiljer från LINQ. En stream går bara att använda en gång:

```java
var s = number.stream();
s.count();
s.count();   // IllegalStateException: stream has already been operated upon or closed
```

Vill du köra samma fråga flera gånger skapar du en ny stream varje gång, till exempel med en `Supplier<Stream<Integer>>`.

För en vanlig `ArrayList` binds strömmen till listan först när slutoperationen körs. Lägger du till ett element efter att du skrivit `filter` men före `toList()` så kommer det med:

```java
var question = number.stream().filter(t -> t > 5);  // ingen beräkning än
number.add(99);
var result = question.toList();                     // [8, 9, 7, 6, 99]
```

Förlita dig inte på det. Ändra aldrig källan medan en stream körs, särskilt inte inifrån ett lambdauttryck.

## Snabbreferens

| Metod | Vad den gör |
|-------|-------------|
| `filter(x -> ...)` | Filtrera: behåll de som matchar |
| `map(x -> ...)` | Transformera: ny form på varje element |
| `sorted()` / `sorted(comparator)` | Sortera |
| `collect(Collectors.groupingBy(...))` | Gruppera i nycklar |
| `findFirst()` | Första elementet som `Optional` |
| `anyMatch` / `allMatch` | Finns något / gäller det alla? |
| `count` / `sum` / `max` / `min` / `average` | Aggregera |
| `limit(n)` / `skip(n)` | Paginering |
| `distinct()` | Ta bort dubbletter |
| `toList()` | Samla resultatet i en lista |

## Koppla ihop samlingar (join)

Java har ingen `Join`-metod i streams. Det som i SQL är ett INNER JOIN skriver du med `flatMap`: för varje kund, plocka ut kundens ordrar.

```java
record Customer(int id, String name) {}
record Order(int customerId, String product) {}

var customers = List.of(new Customer(1, "Anna"), new Customer(2, "Björn"), new Customer(3, "Clara"));
var orders = List.of(new Order(1, "Laptop"), new Order(2, "Mus"), new Order(1, "Tangentbord"));

customers.stream()
        .flatMap(c -> orders.stream()
                .filter(o -> o.customerId() == c.id())
                .map(o -> c.name() + ": " + o.product()))
        .forEach(System.out::println);
```

### Utskrift

```
Anna: Laptop
Anna: Tangentbord
Björn: Mus
```

`Clara` är inte med, eftersom INNER JOIN bara returnerar matchande rader.

Inner loopen går igenom alla ordrar för varje kund. Är listorna stora lägger du ordrarna i en `Map` först med `groupingBy`, så blir uppslaget snabbt:

```java
Map<Integer, List<Order>> byCustomer = orders.stream()
        .collect(Collectors.groupingBy(Order::customerId));

for (var c : customers)
    System.out.println(c.name() + " -> " + byCustomer.getOrDefault(c.id(), List.of()).size() + " ordrar");
```

```
Anna -> 2 ordrar
Björn -> 1 ordrar
Clara -> 0 ordrar
```

`getOrDefault` ger oss Claras noll ordrar. Det är i praktiken ett LEFT JOIN.

## Alla rader från båda sidor (full join)

En full join, där alla element från båda samlingar tas med, har Java inte heller färdig. Lägg samlingarna i varsin `Map` på nyckeln och gå igenom alla nycklar:

```java
record City(int id, String city) {}

var left = List.of(new Customer(1, "Anna"), new Customer(2, "Björn"), new Customer(3, "Clara"));
var right = List.of(new City(2, "Göteborg"), new City(3, "Stockholm"), new City(4, "Malmö"));

Map<Integer, Customer> l = left.stream().collect(Collectors.toMap(Customer::id, c -> c));
Map<Integer, City> r = right.stream().collect(Collectors.toMap(City::id, c -> c));

new TreeSet<>(Stream.concat(l.keySet().stream(), r.keySet().stream()).toList()).forEach(id -> {
    String name = l.containsKey(id) ? l.get(id).name() : "(ingen)";
    String city = r.containsKey(id) ? r.get(id).city() : "(ingen stad)";
    System.out.println(id + ": " + name + " — " + city);
});
```

### Utskrift

```
1: Anna — (ingen stad)
2: Björn — Göteborg
3: Clara — Stockholm
4: (ingen) — Malmö
```

| Join-typ | Så gör du i Java |
|----------|------------------|
| Inner join | `flatMap` med `filter` på nyckeln |
| Left join | `groupingBy` + `getOrDefault` |
| Full join | Två `Map` och en union av nycklarna |

Behöver du joina stora mängder data är det oftast databasens jobb, inte streamens. Se kapitlet om SQL.

## Filtrera på typ

I en lista med ett gemensamt interface ligger objekt av olika slag. Java har ingen `OfType`, men `filter` med `isInstance` och `map` med `cast` gör samma sak:

```java
sealed interface Character permits Hero, Monster, Wizard { String name(); }
interface Healer { void heal(Character c); }
record Hero(String name, int hp) implements Character {}
record Monster(String name, int hp) implements Character {}
record Wizard(String name, int hp) implements Character, Healer {
    public void heal(Character c) { System.out.println(name + " läker " + c.name()); }
}

List<Character> scene = List.of(new Hero("Mira", 100), new Monster("Gruff", 60), new Wizard("Zelda", 70));

scene.stream().filter(Hero.class::isInstance).map(Hero.class::cast)
        .forEach(h -> System.out.println("Hjälte: " + h.name()));

scene.stream().filter(Healer.class::isInstance).map(Healer.class::cast)
        .forEach(h -> h.heal(scene.get(0)));
```

### Utskrift

```
Hjälte: Mira
Zelda läker Mira
```

Det fungerar lika bra på en klass som på ett [interface](../oop/inheritance.md).

## TL;DR

Streams = deklarativt arbete med samlingar. `filter` filtrerar, `map` transformerar, `sorted` sorterar och `collect` samlar ihop. Kedja metoderna för läsbar, kompakt kod. En stream körs först vid slutoperationen, och går bara att använda en gång. Glöm inte det när något "inte händer".
