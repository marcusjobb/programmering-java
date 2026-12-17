---
title: Datum och tid
author: Marcus Ackre Medina
description: "Datum och tid är svårare än de ser ut. Paketet java.time hanterar tidszoner, skottår och sommartid åt dig."
parent: Variabler
nav_order: 300
---
# Datum och tid

Datum och tid är svårare än de ser ut. Tidszoner, skottår, sommartid, antalet dagar i månader: allt detta hanterar Java åt dig om du använder rätt typer. De finns i paketet `java.time` (sedan Java 8), och alla typerna är **oföränderliga**: `plusDays(1)` ändrar inget utan returnerar ett nytt objekt.

Använd aldrig de gamla `java.util.Date` och `Calendar` i ny kod. De är krångliga och dåligt designade.

| Typ | Lagrar | Typiskt användningsfall | Motsvarighet i C# |
|-----|--------|------------------------|-------------------|
| `LocalDateTime` | Datum + tid, utan tidszon | Möte i kalendern | `DateTime` |
| `LocalDate` | Bara datum | Födelsedag, deadline | `DateOnly` |
| `LocalTime` | Bara tid | Öppettider, alarm | `TimeOnly` |
| `Instant` | En tidpunkt på tidslinjen (UTC) | Tidsstämplar, loggar | `DateTime.UtcNow` |
| `ZonedDateTime` | Datum + tid + tidszon | Flyg mellan tidszoner | `DateTimeOffset` |
| `Duration` | Tidslängd i timmar, minuter, sekunder | Hur länge något tog | `TimeSpan` |
| `Period` | Tidslängd i år, månader, dagar | Åldern på någon | |

## När du läst detta ska du kunna

- Läsa aktuellt datum och tid
- Skapa och jämföra datum
- Formatera datum som text och läsa in text som datum
- Beräkna tidsskillnader med `Duration`, `Period` och `ChronoUnit`
- Välja rätt typ för rätt situation

## Nu

```java
LocalDateTime now = LocalDateTime.now();   // lokal tid
LocalDate today = LocalDate.now();         // dagens datum
Instant utc = Instant.now();               // tidpunkt, oberoende av tidszon
```

## Skapa ett specifikt datum

Observera att månaden räknas från 1 (januari = 1), inte från 0 som i äldre Java.

```java
LocalDate birthday = LocalDate.of(1990, 6, 15);
LocalDateTime meeting = LocalDateTime.of(2026, 10, 1, 9, 30);   // 1 okt 2026 kl 09:30

System.out.println(birthday);
System.out.println(meeting);
```

```text
1990-06-15
2026-10-01T09:30
```

`toString` ger ISO-format: `T` skiljer datum och tid.

### Läsa delar

```java
LocalDateTime t = LocalDateTime.of(2026, 9, 16, 14, 32, 7);

System.out.println(t.getYear());         // 2026
System.out.println(t.getMonthValue());   // 9
System.out.println(t.getMonth());        // SEPTEMBER
System.out.println(t.getDayOfMonth());   // 16
System.out.println(t.getHour());         // 14
System.out.println(t.getDayOfWeek());    // WEDNESDAY
```

## LocalDate och LocalTime

Tydligare och säkrare när du faktiskt bara behöver en av delarna.

```java
LocalDate deadline = LocalDate.of(2026, 12, 1);
LocalTime opens = LocalTime.of(8, 30);
LocalTime closes = LocalTime.of(17, 0);

System.out.println(deadline + " " + opens + " " + closes);
```

```text
2026-12-01 08:30 17:00
```

## Formatera datum som text

Formatering görs med `DateTimeFormatter`:

```java
Locale sv = Locale.of("sv", "SE");

System.out.println(t.format(DateTimeFormatter.ofPattern("yyyy-MM-dd")));
System.out.println(t.format(DateTimeFormatter.ofPattern("d MMMM yyyy", sv)));
System.out.println(t.format(DateTimeFormatter.ofPattern("HH:mm")));
System.out.println(t.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")));
```

```text
2026-09-16
16 september 2026
14:32
2026-09-16 14:32:07
```

Vanliga formatspecificerare (samma som i C#, men var försiktig med stor och liten bokstav):

| Mönster | Exempel |
|---------|---------|
| `yyyy` | 2026 |
| `MM` | 09 (månad) |
| `dd` | 16 |
| `HH` | 14 (24h) |
| `mm` | 32 (minuter, med liten m) |
| `ss` | 07 (sekunder) |
| `MMMM` | september (fullständigt månadsnamn, följer språket) |

`MM` är månad och `mm` är minuter. Blandar du ihop dem får du en förvirrande klocka. Färdiga format finns också, som `DateTimeFormatter.ISO_LOCAL_DATE`.

## Läsa in datum från text

```java
LocalDate parsed = LocalDate.parse("2026-12-01");   // ISO-format
System.out.println(parsed);

LocalDate other = LocalDate.parse("01/12/2026", DateTimeFormatter.ofPattern("dd/MM/yyyy"));
System.out.println(other);
```

```text
2026-12-01
2026-12-01
```

Det finns ingen `TryParse`. Ogiltig text ger ett undantag som du fångar:

```java
try {
    LocalDate.parse("inte-ett-datum");
} catch (DateTimeParseException e) {
    System.out.println("Ogiltigt datum: " + e.getMessage());
}
```

```text
Ogiltigt datum: Text 'inte-ett-datum' could not be parsed at index 0
```

## Duration och Period: tidslängder

`Duration` mäter tid i timmar, minuter och sekunder. `Period` mäter i kalendertid: år, månader och dagar.

```java
System.out.println(Duration.ofHours(1));
System.out.println(Duration.ofMinutes(30));
System.out.println(Duration.ofDays(7));
System.out.println(Period.ofDays(7));
System.out.println(Period.of(1, 2, 3));
```

```text
PT1H
PT30M
PT168H
P7D
P1Y2M3D
```

Skillnaden spelar roll: en dag med sommartid kan vara 23 eller 25 timmar långt, men det är alltid en dag.

### Beräkna tidsskillnad

```java
LocalDate start = LocalDate.of(2026, 1, 1);
LocalDate end = LocalDate.of(2026, 9, 16);

System.out.println(ChronoUnit.DAYS.between(start, end));
System.out.println(Period.between(start, end));

Duration diff = Duration.between(start.atStartOfDay(), end.atStartOfDay());
System.out.println(diff.toDays() + " dagar, " + diff.toHours() + " timmar");
```

```text
258
P8M15D
258 dagar, 6192 timmar
```

`P8M15D` läses "8 månader och 15 dagar".

### Mäta körtid

För att mäta hur lång tid något tar används `Instant`:

```java
Instant before = Instant.now();
Thread.sleep(500);                  // simulera arbete
Duration elapsed = Duration.between(before, Instant.now());
System.out.println("Tog: " + elapsed.toMillis() + " ms");
```

(`Thread.sleep` kan kasta `InterruptedException`, så metoden behöver `throws InterruptedException` eller en `try`/`catch`.)

### Lägga till tid

```java
System.out.println(t.plusDays(1));
System.out.println(t.plusMonths(1));
System.out.println(t.plusMinutes(10));
```

```text
2026-09-17T14:32:07
2026-10-16T14:32:07
2026-09-16T14:42:07
```

Månader är snälla mot dig: `LocalDate.of(2026, 1, 31).plusMonths(1)` ger `2026-02-28`, eftersom februari inte har 31 dagar.

## Jämföra datum

Jämför med metoder, inte `==` eller `<`:

```java
LocalDate a = LocalDate.of(2026, 1, 1);
LocalDate b = LocalDate.of(2026, 6, 1);

System.out.println(a.isBefore(b));   // true
System.out.println(a.isAfter(b));    // false
System.out.println(a.equals(b));     // false
```

## Tidszoner

När tidszonen spelar roll används `ZonedDateTime`:

```java
ZonedDateTime stockholm = ZonedDateTime.of(t, ZoneId.of("Europe/Stockholm"));
System.out.println(stockholm);
System.out.println(stockholm.withZoneSameInstant(ZoneId.of("America/New_York")));
```

```text
2026-09-16T14:32:07+02:00[Europe/Stockholm]
2026-09-16T08:32:07-04:00[America/New_York]
```

Samma ögonblick, två klockor på väggen. Lagra tidsstämplar som `Instant` (UTC) och omvandla till lokal tid först när du visar dem.

Verkar datum krångligt? Det är det, även för proffs. Skyll på skottåren.

## TL;DR

Använd `LocalDateTime` för tidpunkter utan zon, `LocalDate` när du bara bryr dig om datumet, `LocalTime` för klockslag, `Instant` för tidsstämplar. Beräkna med `Duration` (timmar) och `Period` (dagar, månader, år), formatera med `DateTimeFormatter.ofPattern("yyyy-MM-dd")`. Alla typer är oföränderliga.
