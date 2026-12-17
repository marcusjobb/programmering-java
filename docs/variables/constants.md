---
title: Konstanter
author: Marcus Ackre Medina
description: "En konstant är ett värde som aldrig ändras. I Java gör nyckelordet final det jobbet."
parent: Variabler
nav_order: 150
---
# Konstanter

En konstant är ett värde som aldrig ändras under programmets körning. I Java används nyckelordet `final`, ofta tillsammans med `static`.

## När du läst detta ska du kunna

- Skapa konstanter med `static final`
- Förklara skillnaden mellan en `final` variabel och ett oföränderligt objekt
- Använda `final` på fält, klasser och metoder
- Följa namnkonventionen för konstanter

## static final: en konstant för hela klassen

För en riktig konstant, ett värde som är samma överallt, kombinerar du `static` och `final`:

```java
static final double PI = 3.14159265358979;
static final int MAX_SCORE = 100;
static final String VERSION = "1.0.0";

System.out.println("Pi = " + PI);
System.out.println("Max poäng: " + MAX_SCORE + " " + VERSION);
```

```text
Pi = 3.14159265358979
Max poäng: 100 1.0.0
```

`final` betyder att variabeln bara kan tilldelas **en** gång. Försöker du ändra den säger kompilatorn nej:

```java
final int local = 5;
local = 6;   // kompileringsfel: cannot assign a value to final variable local
```

`static` betyder att konstanten tillhör klassen i stället för varje objekt. Utan `static` får varje objekt sin egen kopia av samma värde, vilket är slöseri.

Apropå Pi, om du vill memorisera siffrorna kolla den här [videon](https://www.youtube.com/watch?v=XanjZw5hPvE).

## final-fält som sätts i konstruktorn

Ett `final`-fält behöver inte få sitt värde direkt. Det kan sättas exakt en gång, i konstruktorn. Då är värdet känt först när programmet kör, men aldrig ändras efter det:

```java
class Configuration {
    private final String connectionString;
    private final LocalDateTime startTime;

    Configuration(String connectionString) {
        this.connectionString = connectionString;
        this.startTime = LocalDateTime.now();
    }

    String connectionString() { return connectionString; }
    LocalDateTime startTime() { return startTime; }
}

var config = new Configuration("jdbc:sqlite:min.db");
System.out.println(config.startTime());
```

```text
2026-09-16T09:23:11
```

(Tiden du ser blir förstås en annan. Exemplet är körd med en fast tid så att utskriften kan visas.)

Samma sak går att göra för lokala variabler: `final int late;` deklareras utan värde och tilldelas senare, men bara en gång på varje väg genom koden.

## Final betyder inte oföränderlig

Det här är den klassiska fällan. `final` låser **variabeln**, inte objektet den pekar på:

```java
final List<String> names = new ArrayList<>();
names.add("Kalle");
names.add("Pelle");
System.out.println(names);   // [Kalle, Pelle], listan ändrades visst
// names = new ArrayList<>(); // kompileringsfel: variabeln är låst
```

```text
[Kalle, Pelle]
```

Referensen `names` kan aldrig peka någon annanstans, men innehållet i listan kan ändras fritt. Vill du ha en lista som inte går att ändra, använd `List.of(...)`:

```java
final List<String> locked = List.of("A", "B");
locked.add("C");   // kastar UnsupportedOperationException
```

För primitiva typer och `String` är skillnaden osynlig, eftersom de inte går att ändra på plats.

## final på klasser och metoder

`final` används även utanför variabler:

| Var | Betydelse |
|-----|-----------|
| `final` variabel eller fält | Kan tilldelas en gång |
| `final` metod | Kan inte överskuggas (`@Override`) i en subklass |
| `final` klass | Kan inte ärvas, till exempel `String` |

Det är samma sak som `sealed` på en klass i C#. I Java finns dessutom `sealed` på riktigt, för att begränsa *vilka* klasser som får ärva, se [Sealed](../oop/sealed.md).

## Enum för fasta mängder

Hör flera konstanter ihop, som veckodagar eller betygssteg, är en `enum` bättre än en rad `static final int`. Se [Enum](enum.md).

## Konvention: namngivning

Konstanter skrivs med VERSAler och understreck (SCREAMING_SNAKE_CASE):

```java
static final int MAX_COUNT = 50;   // Java-stil
static final int maxCount = 50;    // fungerar, men ser ut som en vanlig variabel
```

Det är tvärtemot C#, som föredrar PascalCase (`MaxCount`).

## Vad är const?

`const` är ett reserverat ord i Java, men det används inte till något. Det finns bara för att språkdesignerna ville hålla det ledigt. Använd `static final`.

Dyker samma siffra upp på tre ställen? Ge den ett namn, så tackar du dig själv senare.

## TL;DR

`static final` + VERSALER = konstant. `final` låser variabeln, inte objektet den pekar på. `final` fält kan sättas i konstruktorn. `final` på klass eller metod stoppar arv respektive överskuggning.
