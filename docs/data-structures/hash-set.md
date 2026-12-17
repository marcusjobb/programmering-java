---
title: HashSet
description: "HashSet<E> lagrar element utan dubbletter och utan garanterad ordning. contains, add och remove kostar O(1)."
parent: Datastrukturer
nav_order: 150
---

# HashSet&lt;E&gt;

`HashSet<E>` lagrar element utan dubbletter och utan garanterad ordning. `contains`, `add` och `remove` kostar `O(1)`, oberoende av hur stor samlingen är.

## TL;DR

- Inga dubbletter: `add` ignorerar element som redan finns och returnerar `false`.
- Ingen ordning: iterationsordningen är odefinierad.
- `contains` är konstant tid, till skillnad från `List<E>` som är `O(n)`.
- Mängdoperationer (union, snitt, differens) görs med `addAll`, `retainAll` och `removeAll`.

---

## Grundläggande användning

```java
var colours = new HashSet<String>();

boolean a = colours.add("Röd");    // true
boolean b = colours.add("Blå");    // true
boolean c = colours.add("Röd");    // false: finns redan

System.out.println(colours.size()); // 2

// Skapa från en lista: dubbletter faller bort automatiskt
var unique = new HashSet<>(Arrays.asList("Röd", "Blå", "Grön", "Röd", "Blå", "Gul"));
System.out.println(unique.size()); // 4
```

---

## Vanliga metoder

```java
var number = new HashSet<>(Set.of(1, 2, 3, 4, 5));

number.add(6);              // true: lades till
number.add(3);              // false: finns redan
number.contains(3);         // true: O(1)
number.remove(5);           // true: borttaget
number.size();              // antal element

// Jämförelse
number.equals(Set.of(1, 2, 3, 4, 6));              // true: ordningen spelar ingen roll
number.containsAll(Set.of(1, 2, 3));               // true: delmängd
!Collections.disjoint(number, Set.of(3, 7, 8));    // true: delar elementet 3
```

Java har ingen `isSubsetOf` eller `overlaps`. `containsAll` och `Collections.disjoint` gör samma jobb.

---

## Mängdoperationer

```java
var a = new HashSet<>(Set.of("Anna", "Pelle", "Kalle"));
var b = Set.of("Pelle", "Sara", "Johan");

// Union: alla element från båda (inga dubbletter)
var union = new HashSet<>(a);
union.addAll(b);          // Anna, Pelle, Kalle, Sara, Johan

// Snitt: bara vad som finns i båda
var intersection = new HashSet<>(a);
intersection.retainAll(b);   // Pelle

// Differens: vad som finns i a men inte b
var difference = new HashSet<>(a);
difference.removeAll(b);     // Anna, Kalle

// Symmetrisk differens: vad som finns i exakt ett av dem
var symDiff = new HashSet<>(union);
symDiff.removeAll(intersection);  // Anna, Kalle, Sara, Johan
```

Metoderna ändrar originalet. Skapa alltid en kopia (`new HashSet<>(original)`) om du vill behålla ursprungssamlingen. Utskrift (sorterad med `TreeSet` för att ordningen ska bli stabil): union `[Anna, Johan, Kalle, Pelle, Sara]`, snitt `[Pelle]`, differens `[Anna, Kalle]`, symmetrisk differens `[Anna, Johan, Kalle, Sara]`.

---

## Praktiska användningsfall

```java
// Ta bort dubbletter från en lista, och behåll ordningen
var medDubbletter = List.of("Anna", "Pelle", "Anna", "Kalle", "Pelle");
var unique = new LinkedHashSet<>(medDubbletter);   // [Anna, Pelle, Kalle]

// Snabb behörighetskontroll
var allowedUser = Set.of("admin", "moderator", "editor");
if (allowedUser.contains(loggedInUser)) { /* ... */ }

// Spåra besökta noder i en graftraversering
static void dfs(Map<Integer, List<Integer>> graph, int id, Set<Integer> visited) {
    if (!visited.add(id)) return;   // add returnerar false om den redan finns
    System.out.print(id + " ");
    for (int neighbour : graph.get(id))
        dfs(graph, neighbour, visited);
}
```

`Set.of(...)` ger en set som inte går att ändra. `allowed.add("x")` kastar `UnsupportedOperationException`, och två lika element i `Set.of(1, 1)` ger `IllegalArgumentException: duplicate element: 1`.

---

## HashSet, LinkedHashSet eller TreeSet?

| Egenskap          | HashSet&lt;E&gt;    | LinkedHashSet&lt;E&gt; | TreeSet&lt;E&gt;     | List&lt;E&gt; |
|-------------------|---------------------|------------------------|----------------------|---------------|
| Dubbletter        | Tillåts inte        | Tillåts inte           | Tillåts inte         | Tillåts       |
| Ordning           | Ingen               | Insättningsordning     | Sorterad             | Bevaras       |
| Indexering        | Nej                 | Nej                    | Nej                  | Ja            |
| contains          | `O(1)`              | `O(1)`                 | `O(log n)`           | `O(n)`        |

Välj `HashSet<E>` när du behöver unikhet eller snabb uppslagning. Välj `TreeSet<E>` när du vill ha dem sorterade (`first()`, `ceiling(4)` och liknande). Välj `List<E>` när ordning eller indexering spelar roll.

---

## Anpassad likhetslogik

Om du lagrar egna objekt måste du skriva `equals` och `hashCode`, annars jämförs referenserna och inte innehållet. De två ska alltid skrivas ihop.

```java
class Person {
    String name;
    int age;

    Person(String name, int age) { this.name = name; this.age = age; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Person p && name.equals(p.name) && age == p.age;
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}

var people = new HashSet<Person>();
people.add(new Person("Pelle", 25));
people.add(new Person("Pelle", 25));   // ignoreras: lika
System.out.println(people.size());     // 1
```

Utan `equals` och `hashCode` hade storleken blivit 2. Är objektet ett `record` får du båda gratis.

Case-insensitiv jämförelse för strängar gör du med en `TreeSet` och en comparator:

```java
var emails = new TreeSet<String>(String.CASE_INSENSITIVE_ORDER);
emails.add("pelle@example.com");
emails.add("PELLE@EXAMPLE.COM");   // ignoreras
System.out.println(emails.size()); // 1
```

---

Tänk gästlista i dörren: antingen står du på den eller så gör du inte det. Och ingen står där två gånger.

## Övningar

1. Ta bort dubbletter från en lista med 10 namn och skriv ut hur många unika som finns kvar.
2. Givet två listor med behörigheter, hitta vilka behörigheter som är gemensamma.
3. Bygg en besöksräknare som skiljer på första besök och återkommande besök.
