---
title: Språkhistorik
author: Marcus Ackre Medina
description: "Referenssida över vad som tillkommit i Java från version 8 till 25, med LTS-versionerna markerade."
parent: Grunder
nav_order: 50
---
# Språkhistorik

Referenssida över vad som tillkommit i Java sedan version 8 (2014) fram till Java 25 (2025). Tänkt som komplement till ämnessidorna, inte en ersättning. Se [Java: ett kraftfullt programmeringsspråk](language-origin.md) för sammanhanget.

## Vad är LTS?

Sedan 2018 kommer en ny Java-version var sjätte månad (mars och september). De flesta är kortlivade. Var tredje år utses en version till **LTS** (Long-Term Support), som får uppdateringar i många år. Det är LTS-versionerna företag stannar på, och därför är det de du ska känna till.

| Version | Utgiven | LTS |
|---------|---------|-----|
| Java 8 | mars 2014 | **LTS** |
| Java 11 | september 2018 | **LTS** |
| Java 17 | september 2021 | **LTS** |
| Java 21 | september 2023 | **LTS** |
| Java 25 | september 2025 | **LTS** |

Den här boken är kontrollerad mot Java 21.

## Java 8 (LTS), 2014

| Funktion | Användning |
|---|---|
| Lambda-uttryck | `names.forEach(n -> System.out.println(n));` |
| Streams | `list.stream().filter(...).map(...).toList()` |
| `Optional` | Ett returvärde som kanske saknas |
| `java.time` | `LocalDate`, `Duration`, ersätter `Date` och `Calendar` |
| Default-metoder | Implementation direkt i ett interface |

## Java 9 till 10, 2017 till 2018

| Version | Funktion | Användning |
|---|---|---|
| 9 | Moduler (JPMS) | `module-info.java` |
| 9 | `List.of`, `Set.of`, `Map.of` | Oföränderliga samlingar på en rad |
| 9 | `jshell` | Interaktiv Java i terminalen |
| 10 | `var` | `var names = new ArrayList<String>();`, se [var](../variables/var.md) |

## Java 11 (LTS), 2018

| Funktion | Användning |
|---|---|
| `HttpClient` | Standardbibliotekets egen HTTP-klient |
| Nya `String`-metoder | `isBlank()`, `strip()`, `lines()`, `repeat(3)` |
| Köra en källfil direkt | `java Hello.java` utan separat `javac` |
| `var` i lambda-parametrar | `(var x, var y) -> x + y` |

## Java 12 till 16, 2019 till 2021

| Version | Funktion | Användning |
|---|---|---|
| 14 | Switch-uttryck | `var x = switch (n) { case 1 -> "ett"; default -> "annat"; };` |
| 14 | Hjälpsamma `NullPointerException` | Meddelandet säger *vad* som var `null` |
| 15 | Textblock | `"""..."""`, se [Raw strings och textblock](../variables/raw-strings.md) |
| 16 | Records | `record Person(String name, int age) { }` |
| 16 | Mönstermatchning för `instanceof` | `if (obj instanceof String s)` |

## Java 17 (LTS), 2021

| Funktion | Användning |
|---|---|
| Förseglade klasser (sealed) | `sealed interface Shape permits Circle, Square` |
| Starkare inkapsling av JDK-interna klasser | Reflektion in i JDK:s innandöme stoppas som standard |
| Fler `RandomGenerator`-typer | `RandomGenerator.getDefault()` |

## Java 18 till 20, 2022 till 2023

| Version | Funktion | Användning |
|---|---|---|
| 18 | UTF-8 som standardteckenkodning | Samma beteende på alla plattformar |
| 18 | `jwebserver` | Enkel webbserver för statiska filer, för test |
| 19 | Virtuella trådar (preview) | Se Java 21 |

## Java 21 (LTS), 2023

| Funktion | Användning |
|---|---|
| Virtuella trådar | `Thread.ofVirtual().start(...)`, miljontals lätta trådar |
| Mönstermatchning i `switch` | `case Circle c -> ...`, se [Mönstermatchning](../conditionals/pattern-matching.md) |
| Record-mönster | `case Point(int x, int y) -> ...` |
| Sekvenserade samlingar | `list.getFirst()`, `list.getLast()`, `list.reversed()` |

## Java 22 till 24, 2024 till 2025

| Version | Funktion | Användning |
|---|---|---|
| 22 | Namnlösa variabler och mönster | `_` för det du inte använder: `catch (Exception _)` |
| 23 | Markdown i dokumentationskommentarer | `///` med Markdown i stället för HTML och `@`-taggar |
| 24 | Stream Gatherers | Egna mellanoperationer i streams |

Strängmallar (*string templates*) fanns som preview i Java 21 och 22 men drogs tillbaka i Java 23. Skriv inte kod mot dem.

## Java 25 (LTS), 2025

| Funktion | Användning |
|---|---|
| Kompakta källfiler och instans-`main` | `void main() { ... }` utan klass, se [Programstruktur](program-structure.md) |
| Flexibla konstruktorkroppar | Kod får ligga före `super(...)` så länge den inte använder objektet |
| Modulimport | `import module java.base;` hämtar in ett helt moduls publika paket |
| Scoped values | Skrivskyddad, begränsad ersättare till `ThreadLocal` |

> Funktionerna från Java 22 och framåt är hämtade ur OpenJDK:s releaseinformation och är inte körda i den här boken, som använder Java 21.

## TL;DR

Java utvecklas i halvårssteg, men det är de fem LTS-versionerna (8, 11, 17, 21, 25) som används i produktion. Tumregel: `var` och textblock kom före 17, records och `sealed` med 17, mönstermatchning i `switch` med 21, och 25 gör det enklare att skriva sitt första program.
