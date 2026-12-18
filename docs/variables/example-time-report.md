---
title: "Exempel: Arbetad tid"
author: Marcus Ackre Medina
description: "Slutet av månaden, timrapporten ska in. Vi låter Java summera arbetad tid med variabler för varje dag och vecka."
parent: Variabler
nav_order: 330
---
# Exempel: Arbetad tid

Slutet av månaden, och timrapporten ska in. Vi låter Java summera, så slipper vi räkna på fingrarna.

Vi ska räkna ut arbetad tid på en månad. Vi gör det genom att skapa variabler för varje dag och varje vecka, och sedan en variabel för hela månaden.

## Kod

Det är fyra veckor, så vi markerar varje dag med en siffra för vilken vecka den tillhör (`monday1`, `monday2`, ...), och skapar en variabel för varje vecka. Vi använder `double` för att få plats med halvtimmar. Skulle vi välja `float` måste varje decimaltal skrivas med `f` (`7.5f`), annars kompilerar det inte, och vi sparar ändå ingenting som märks.

```java
public class Main {
  public static void main(String[] args) {

    // Vecka 1
    double monday1 = 7.5; // 7 timmar och 30 minuter
    double tuesday1 = 8;
    double wednesday1 = 8;
    double thursday1 = 9; // Personalmöte
    double friday1 = 6;
    double week1 = monday1 + tuesday1 + wednesday1 + thursday1 + friday1;

    // Vecka 2
    double monday2 = 8;
    double tuesday2 = 8.5;
    double wednesday2 = 8.5;
    double thursday2 = 9; // Personalmöte
    double friday2 = 5.5;
    double week2 = monday2 + tuesday2 + wednesday2 + thursday2 + friday2;

    // Vecka 3
    double monday3 = 8.5;
    double tuesday3 = 8.5;
    double wednesday3 = 8.5;
    double thursday3 = 9; // Personalmöte
    double friday3 = 6;
    double week3 = monday3 + tuesday3 + wednesday3 + thursday3 + friday3;

    // Vecka 4
    double monday4 = 8;
    double tuesday4 = 8.5;
    double wednesday4 = 8.5;
    double thursday4 = 9; // Personalmöte
    double friday4 = 6;
    double week4 = monday4 + tuesday4 + wednesday4 + thursday4 + friday4;

    // Månad
    double month = week1 + week2 + week3 + week4;
    double averagePerWeek = month / 4;
    double averagePerDay = month / 20;

      // Rapport
      System.out.println("Arbetad tid denna månad: " + month + " timmar");
      System.out.println("Genomsnittlig arbetad tid per vecka: " + averagePerWeek + " timmar");
      System.out.println("Genomsnittlig arbetad tid per dag: " + averagePerDay + " timmar");
      System.out.println(week1 + " " + week2 + " " + week3 + " " + week4);

    // Rapport
    System.out.println("Arbetad tid denna månad: " + month + " timmar");
    System.out.println("Genomsnittlig arbetad tid per vecka: " + averagePerWeek + " timmar");
    System.out.println("Genomsnittlig arbetad tid per dag: " + averagePerDay + " timmar");
  }
}
```

Detta ger oss resultatet:

```text
Arbetad tid denna månad: 158.5 timmar
Genomsnittlig arbetad tid per vecka: 39.625 timmar
Genomsnittlig arbetad tid per dag: 7.925 timmar
```

Vi kan också titta på veckorna var för sig: `week1` är 38.5, `week2` är 39.5, `week3` är 40.5 och `week4` är 40. Ihop blir det 158.5 timmar, och eftersom vi delar med 4 respektive 20 (fyra veckor, tjugo arbetsdagar) får vi genomsnitten. `System.out.println` skriver alltid decimalpunkt, oavsett datorns språkinställning.

## Andra tillvägagångssätt

Vårt program, trots sin enkla form, har tydlig kod som är lätt att läsa, och som du faktiskt kan använda. Enda nackdelen är att du får skriva minuter i decimalform. Det går att lösa, men se upp:

```java
double wrong = 8 + 15 / 60;        // heltalsdivision: 15 / 60 blir 0
double right = 8 + 15 / 60.0;      // 8 timmar och 15 minuter, eller 8.25 timmar
System.out.println(wrong + " " + right);
```

```text
8.0 8.25
```

Båda talen i `15 / 60` är heltal, så svaret blir ett heltal (0) som sedan görs om till `8.0`. Skriv `60.0` så räknas det som decimaltal. Vill du slippa kluringarna har Java en egen typ för tidslängder, `Duration`:

```java
import java.time.Duration;

Duration wednesday = Duration.ofHours(8).plusMinutes(15);   // 8 timmar och 15 minuter
System.out.println(wednesday.toMinutes() / 60.0);           // 8.25
System.out.println(wednesday);                              // PT8H15M
```

`Duration` håller reda på timmar och minuter åt dig. Skriver du ut den får du ISO-formatet `PT8H15M` (period, tid, 8 timmar, 15 minuter), och `toMinutes() / 60.0` ger dig hela tiden som ett decimaltal. Fler tidstyper finns i [Datum och tid](date-and-time.md).

## Lärdomar av detta

- Bra namngivning av variabler gör koden lättare att läsa.
- Beräkning av minuter kan vara bråkigt.
- Vår kod är som ett Excel-blad: lätt att överblicka, ändra och felsöka.
- Vi använder variabler för allt vi ska hålla koll på. Variablerna är våra "minneslappar".

## Summan av kardemumman

Vi har skapat variabler för varje dag och vecka, och sedan en för hela månaden och för genomsnitten. Eftersom vi är programmerare vill vi förenkla detta, och det kan vi göra med loopar, metoder och listor. Det är sådant vi tittar på längre fram i boken, till exempel i [Loopar](../loops/index.md).
