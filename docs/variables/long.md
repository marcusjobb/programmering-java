---
title: Long
author: Marcus Ackre Medina
description: "long är ett 64-bitars heltal som tar vid där int tar slut: tidsstämplar, stora id-nummer och allt som kan passera 2,1 miljarder."
parent: Variabler
nav_order: 80
---
# Long

En `int` rymmer drygt 2,1 miljarder. Det låter mycket tills du räknar millisekunder, byte i en stor fil eller jordens befolkning. Då behöver du `long`.

## TL;DR

`long` är ett 64-bitars heltal, från ungefär -9,2 till 9,2 triljoner. Den tar dubbelt så mycket minne som `int`. Använd den när talen kan bli för stora för en `int`, inte för säkerhets skull. Skriv stora tal med `L` på slutet.

## När du läst detta ska du kunna

- Förklara vad `long` är och när `int` inte räcker
- Skilja på den primitiva `long` och wrapper-klassen `Long`
- Skriva `long`-literaler med `L`
- Undvika fällan där en uträkning blir `int` innan den blir `long`

## Vad är long?

```java
System.out.println(Long.MIN_VALUE + " " + Long.MAX_VALUE);
```

```text
-9223372036854775808 9223372036854775807
```

`long` är en primitiv 64-bitars datatyp, dubbelt så stor som `int`. Du skriver stora tal med understreck för läsbarhet, och med `L` på slutet. I Java är `L` **obligatoriskt** när talet inte ryms i en `int`:

```java
long big = 3_000_000_000L;   // utan L kompilerar det inte: "integer number too large"
```

Skriv alltid **stort** `L`. Ett litet `l` ser ut som en etta, och då är det kört.

## Klassen Long

Bredvid den primitiva `long` finns klassen `java.lang.Long`. Det är inget alias, utan en så kallad wrapper-klass: ett objekt som håller ett `long`-värde. Du behöver den när du ska lägga tal i en `List<Long>` (generics tar inte primitiva typer), eller när värdet ska kunna vara `null`. Java gör om mellan de två åt dig, det kallas autoboxing:

```java
Long boxed = 42L;                          // autoboxing: long blir Long
long plain = boxed;                        // och tillbaka igen
long parsed = Long.parseLong("9000000000"); // text till long
System.out.println(parsed + " " + boxed.equals(42L) + " " + Long.compare(1, 2));
```

```text
9000000000 true -1
```

Klassen har också verktygsmetoder som `Long.parseLong`, `Long.compare`, `Long.MAX_VALUE` och `Long.MIN_VALUE`. Jämför `Long`-objekt med `.equals`, inte med `==`.

## Fördelar med Long

Användningen av long erbjuder flera fördelar inom programmering:

1. **Stor Datamängd**: Long möjliggör hantering av enorma heltalsvärden, vilket är oumbärligt när man arbetar med stora datamängder och beräkningar.

2. **Exakt Tidsrepresentation**: Genom att använda long för tidsstämplar kan vi representera tidsintervall med precision, vilket är värdefullt i applikationer som kräver exakt tidsbehandling.

3. **Effektiv Beräkning**: Long är optimalt för situationer där int inte är tillräckligt stort, samtidigt som det inte krävs flyttalsberäkningar (decimaltal).

## Begränsningar

Trots alla fördelar finns det några begränsningar med long:

1. **Större Minnesanvändning**: Eftersom long använder 64-bitars representation tar det upp mer minnesutrymme jämfört med datatyper som int eller short. Användning av long där det inte är nödvändigt kan påverka prestanda och minnesanvändning negativt.

2. **Prestanda**: Beräkningar med long kan vara något långsammare än med mindre datatyper, särskilt på plattformar med begränsade resurser. Detta kan vara av betydelse i prestandakänsliga applikationer.

## Användningsområden

Long har olika användningsområden där dess kapacitet för att hantera stora heltalsvärden blir ovärderlig:

1. **Tidshantering**: Använd long för att representera tidsstämplar, såsom UNIX-timestamps eller tidsintervall.

2. **Unika Identifierare**: Generera och hantera långa unika identifierare för objekt eller datastrukturer.

3. **Räkna Iterationer**: I vissa algoritmer kan long användas för att räkna iterationer i loopar där int:s kapacitet är begränsad.

## Exempel: ett projekts tidslinje

Tid är den klassiska användningen. Datorer räknar ofta tid som antal millisekunder sedan 1 januari 1970 (Unix-tid), och det talet passerade `int` för länge sedan. Vi bygger ett system som spårar ett projekts tidslinje:

```java
long projectStartDate = LocalDate.of(2023, 1, 1).atStartOfDay().toInstant(ZoneOffset.UTC).toEpochMilli();
long projectEndDate = LocalDate.of(2023, 7, 1).atStartOfDay().toInstant(ZoneOffset.UTC).toEpochMilli();
long projectDuration = projectEndDate - projectStartDate;

System.out.println("Projektets totala längd: " + projectDuration + " millisekunder.");
System.out.println(Duration.ofMillis(projectDuration).toDays());
```

```text
Projektets totala längd: 15638400000 millisekunder.
181
```

Det gick åt 181 dagar. Siffrorna för 1 januari och 1 juli 2023 är 1672531200000 och 1688169600000. Går det andra hållet, från talet till ett datum, gör `Instant.ofEpochMilli(1672531200000L)` det åt dig och ger `2023-01-01T00:00:00Z`.

## Fällan: int räknar först

Det här är den klassiska long-buggen:

```java
int perDay = 2_000_000_000;
long wrong = perDay * 3;         // multiplikationen sker i int, först därefter blir det en long
long right = (long) perDay * 3;  // gör om en av dem till long först
System.out.println("wrong: " + wrong + ", right: " + right);
```

```text
wrong: 1705032704, right: 6000000000
```

Variabeln som tar emot svaret är en `long`, men uträkningen `perDay * 3` är mellan två `int` och blir en `int` som svämmar över tyst. Gör om en operand till `long` *innan* du räknar.

Från `int` till `long` går det av sig självt. Åt andra hållet krävs en explicit cast, och om talet inte får plats får du ett helt annat tal: `(int) 3_000_000_000L` blir `-1294967296`. Även `long` kan svämma över: `Long.MAX_VALUE + 1` blir tyst `Long.MIN_VALUE`. Vill du ha ett fel i stället för ett konstigt tal använder du `Math.addExact(Long.MAX_VALUE, 1L)`, som kastar `ArithmeticException: long overflow`.

## Termer

Här finns en lista på termer som används i artikeln:

| Term       | Förklaring                                                  |
| ---------- | ------------------------------------------------------------ |
| `long` | Primitiv 64-bitars heltalstyp. |
| `Long` | Wrapper-klass som håller ett `long`-värde, behövs i `List<Long>` och när värdet kan vara `null`. |
| `L` | Suffix som visar att en literal är en `long`. |
| Unix-tid | Antal sekunder (eller millisekunder) sedan 1 januari 1970. |
| Autoboxing | Java gör automatiskt om mellan `long` och `Long`. |
| Cast | Explicit omvandling mellan typer, `(int) x`. |

## Slutsats

Grattis! Du har nu upptäckt den fascinerande världen av `long` inom Java-programmering. Du har lärt dig hur long hanterar stora heltalsvärden och hur det kan användas för att representera tid och datum med precision. Genom att behärska `long`, `Long` och fällan med `int` som räknar först kan du skriva mer robust och kraftfull kod. Fortsätt din resa som programmerare och låt din kreativitet blomstra i mötet med nya utmaningar. Lycka till!

Glöm inte `L` på slutet av stora tal. Stort L, för ett litet l ser ut som en etta och då är det kört.

## Obligatorisk dad joke:

Varför älskar programmerare att arbeta med long?

För att de kan hålla fast vid det största i livet, hela tiden!
