---
title: StringJoiner / String.join
author: Marcus Ackre Medina
description: "StringJoiner och String.join sätter ihop en lista med en avgränsare mellan varje element, och du slipper det sista kommatecknet."
parent: Stränghantering
nav_order: 250
---
# StringJoiner / String.join

Du har en lista med namn och vill skriva ut dem med komma emellan. Skriver du det för hand i en loop hamnar du alltid i samma pyssel: ett kommatecken för mycket, sist. `StringJoiner` och `String.join` löser det utan krångel.

## När du läst detta ska du kunna

- Slå ihop en lista eller array med `String.join`
- Använda `StringJoiner` med avgränsare, prefix och suffix
- Hantera en tom lista med `setEmptyValue`
- Slå ihop en ström med `Collectors.joining`
- Veta när `StringJoiner` är rätt och när `StringBuilder` är det

## TL;DR

`String.join(", ", items)` returnerar en sträng med alla element, avskilda med `", "`. Behöver du bygga upp texten bit för bit, eller vill ha prefix och suffix, tar du `StringJoiner`. Har du en ström (stream) använder du `Collectors.joining`.

## Tänk pärlor på ett snöre

`StringJoiner` binder ihop flera pärlor (elementen) på en tråd (avgränsaren) till ett smycke av ord. Vi skapar den med en avgränsare och lägger till strängar en efter en:

```java
StringJoiner joiner = new StringJoiner(", "); // komma och mellanslag mellan varje element
joiner.add("Revan"); // I am Revan reborn, and before me you are nothing!
joiner.add("Basila Shan"); // The force is my ally, and a powerful ally it is!
joiner.add("Carth Onasi"); // I guess stupidity and ignorance will never go out of style.
joiner.add("HK-47"); // Query: What is it you wish, meatbag?
joiner.add("Mission Vao"); // I'm not scared of you! Well, maybe a little.
joiner.add("Zaalbar"); // Rrrraaargh!
joiner.add("Darth Traya"); // It is such a quiet thing, to fall. But far more terrible is to admit it.

String result = joiner.toString();
System.out.println(result);
```

```text
Revan, Basila Shan, Carth Onasi, HK-47, Mission Vao, Zaalbar, Darth Traya
```

Inget mer pill för att bli av med det sista kommatecknet.

## När du redan har en lista: String.join

Ligger elementen redan i en array eller lista behöver du inte bygga något själv. `String.join` tar en avgränsare och alla element:

```java
String[] crew = { "Revan", "Basila Shan", "Carth Onasi" };
List<String> fruits = List.of("Äpple", "Banan", "Apelsin");

System.out.println(String.join(", ", crew));       // Revan, Basila Shan, Carth Onasi
System.out.println(String.join(" | ", fruits));    // Äpple | Banan | Apelsin
System.out.println(String.join("-", "a", "b", "c")); // a-b-c
```

`String.join` vill ha text. Har du tal måste du göra om dem först, och det gör du med en ström:

```java
import java.util.stream.Collectors;

System.out.println(List.of(3, 1, 4, 1, 5).stream()
    .map(String::valueOf)
    .collect(Collectors.joining(" | ")));          // 3 | 1 | 4 | 1 | 5

System.out.println(fruits.stream()
    .filter(f -> f.contains("n"))
    .collect(Collectors.joining(", ")));           // Banan, Apelsin
```

Kombinera gärna med `filter` för att välja ut vilka som ska med, som ovan.

## Coola användningsområden

Ett vanligt användningsområde är att bygga text av kolumnnamn:

```java
String[] columns = { "Name", "Species", "HomePlanet" };
String sql = "SELECT " + String.join(", ", columns) + " FROM Jedi";
System.out.println(sql);
```

```text
SELECT Name, Species, HomePlanet FROM Jedi
```

**Obs:** gör det bara med namn som du själv skrivit i koden. Bygger du SQL av text som användaren skrivit in (till exempel ett namn i en `WHERE`) öppnar du för SQL-injection. Då använder du parametrar (`PreparedStatement`), se [SQL](../sql/index.md).

Sökvägar ska du inte skarva ihop med `join` utan med `Path.of`, som sköter snedstrecken åt dig:

```java
import java.nio.file.Path;

String user = "Kyp Durron";
String log = "7 BoE"; // 7 år efter slaget om Endor
Path path = Path.of("/user", user, "documents", "diary", "Log", log + ".txt");
System.out.println(path);
System.out.println("Kära dagbok, idag såg jag Exar Kuns spöke :-O");
```

```text
/user/Kyp Durron/documents/diary/Log/7 BoE.txt
Kära dagbok, idag såg jag Exar Kuns spöke :-O
```

## Prefix och suffix

Här har `StringJoiner` något som `String.join` saknar: du kan ange text som ska stå före och efter hela listan.

```java
StringJoiner list = new StringJoiner(", ", "[", "]");   // avgränsare, prefix, suffix
list.add("Äpple").add("Banan").add("Apelsin");
System.out.println(list);                                // [Äpple, Banan, Apelsin]
```

Med strömmar gör `Collectors.joining(", ", "[", "]")` samma sak.

## Tom lista

En tom `StringJoiner` ger en tom sträng, eller bara prefix och suffix om du angett dem. Vill du ha ett eget meddelande använder du `setEmptyValue`:

```java
StringJoiner none = new StringJoiner(", ", "[", "]");
System.out.println(none);                               // []

none.setEmptyValue("Inga frukter tillgängliga");
System.out.println(none);                               // Inga frukter tillgängliga
```

## Funktioner

| Funktion | Beskrivning | Exempel | Resultat |
| --- | --- | --- | --- |
| `new StringJoiner(CharSequence delimiter)` | Skapar en `StringJoiner` med avgränsare | `new StringJoiner(", ")` | tom, ger `""` |
| `new StringJoiner(delimiter, prefix, suffix)` | Samma, med text före och efter | `new StringJoiner(", ", "[", "]")` | tom, ger `[]` |
| `add(CharSequence)` | Lägger till ett element, och returnerar joinern så du kan kedja | `sj.add("Äpple").add("Banan")` | `Äpple, Banan` |
| `length()` | Längden på resultatet | `new StringJoiner(", ", "[", "]")` med tre frukter | `23` |
| `setEmptyValue(CharSequence)` | Vad `toString()` ger om inget lagts till | `sj.setEmptyValue("Inga frukter")` | `Inga frukter` |
| `merge(StringJoiner)` | Lägger in en annan joiners innehåll som ett enda element | `a.merge(b)` med `a` = `x-y`, `b` = `1+2` | `x-y-1+2` |
| `String.join(delimiter, elements...)` | Sätter ihop en array eller `Iterable` | `String.join(", ", fruits)` | `Äpple, Banan, Apelsin` |
| `Collectors.joining(delimiter, prefix, suffix)` | Samma för en ström | `.collect(Collectors.joining(", "))` | `Äpple, Banan, Apelsin` |

Behöver du bygga text i flera steg, i en loop, med annat än en avgränsare emellan, tar du [StringBuilder](stringbuilder.md). Har du redan en samling och vill ha den som en rad är `String.join` kortare och lättare att läsa.

## Slutsats

Så där har ni det, mäster kodare! `String.join` är det enklaste verktyget för att göra en lista till en rad. `StringJoiner` tar över när du vill ha prefix, suffix eller bygger upp texten under tiden. Ett anrop, en avgränsare, inga hängande kommatecken.

## Obligatorisk dad joke

Varför gillar Java-utvecklare `StringJoiner`? För att den alltid vet var man ska sätta kommatecknen!
