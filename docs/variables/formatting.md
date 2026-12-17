---
title: Formatering och utskrift
author: Marcus Ackre Medina
description: "Escape-tecken och formatering av tal vid utskrift i Java: printf, String.format och NumberFormat."
parent: Variabler
nav_order: 200
---
# Formatering och utskrift

Att skriva ut text är sällan bara "skriv ut den här strängen". Du vill ofta styra hur den ser ut: en ny rad här, ett citattecken där, eller ett tal som ska visas som pengar i stället för en lång decimal. Java har stöd för båda delarna.

## När du läst detta ska du kunna

- Använda de vanligaste escape-tecknen i strängar
- Formatera tal med `printf` och `String.format`
- Veta att språkinställningen (locale) styr decimaltecknet

## Escape-tecken

Ett backslash-tecken (`\`) i en sträng markerar att nästa tecken ska tolkas specialt. `\n` betyder inte "ett n", det betyder "ny rad". Samma idé gäller `\t` (tabulator), `\"` (ett citattecken, trots att citattecken normalt avslutar strängen) och `\\` (ett bokstavligt backslash).

```java
System.out.println("Hej\nVärlden!");                                      // ny rad mellan orden
System.out.println("Mitt namn är Marcus men vissa kallar mig \"Mackan\"."); // citattecken i texten
System.out.println("Sökväg: C:\\Users\\Marcus");                           // bokstavligt backslash
System.out.println("Kol1\tKol2");                                          // tabulator
```

```text
Hej
Världen!
Mitt namn är Marcus men vissa kallar mig "Mackan".
Sökväg: C:\Users\Marcus
Kol1	Kol2
```

Alternativet till många escape-tecken är ett **textblock** (`"""..."""`), där inga specialtecken behöver skrivas. Se [Raw strings och textblock](raw-strings.md).

## Formatera tal vid utskrift

Ett `double` som `1234.5` visas som just `1234.5`. Vill du ha `1 234,50 kr` eller `15,8 %` behöver du en formatkod. I Java skrivs den med `printf` eller `String.format`, där `%` inleder en kod:

```java
Locale sv = Locale.of("sv", "SE");
double price = 1234.5;
double share = 0.1575;

System.out.println(String.format(sv, "Pris: %,.2f kr", price));
System.out.println(String.format(sv, "Andel: %.1f %%", share * 100));
```

```text
Pris: 1 234,50 kr
Andel: 15,8 %
```

`%,.2f` betyder "flyttal, med tusentalsavskiljare, 2 decimaler". `%%` är ett bokstavligt procenttecken. Siffran styr antalet decimaler, så `%.0f` ger inga och `%.4f` ger fyra. Till skillnad från C#:s `P`-format multiplicerar `%f` inte med 100, det gör du själv.

Det finns två sätt att skriva ut direkt med format: `System.out.printf(...)` och `"...".formatted(...)`:

```java
System.out.printf(sv, "%s kostar %,.2f kr%n", "Kaffe", price);
System.out.println("%d st %s".formatted(3, "bullar"));
```

```text
Kaffe kostar 1 234,50 kr
3 st bullar
```

`%n` ger radbrytning som passar operativsystemet.

## Locale: vems decimaltecken?

Anger du ingen `Locale` används datorns inställning. Samma kod ger `1,234.50` på en amerikansk dator och `1 234,50` på en svensk. Vill du ha samma resultat överallt, ange språket själv:

```java
System.out.println(String.format(Locale.US, "%,.2f", price));
```

```text
1,234.50
```

(Den svenska tusentalsavskiljaren är ett hårt mellanslag, inte ett vanligt. Det syns inte med ögat men är viktigt om du jämför strängar.)

## Valuta och procent med NumberFormat

För valuta och procent finns färdiga formaterare som läser av språkets egna regler:

```java
System.out.println(NumberFormat.getCurrencyInstance(sv).format(price));
NumberFormat pct = NumberFormat.getPercentInstance(sv);
pct.setMaximumFractionDigits(1);
System.out.println(pct.format(share));
```

```text
1 234,50 kr
15,8 %
```

Här multipliceras procenten med 100 åt dig (`0.1575` blir `15,8 %`). Utan `setMaximumFractionDigits(1)` avrundas den till `16 %`. Mer om formatmallar finns i [String.format](string-format.md) och [DecimalFormat](decimal-format.md).

Snygg utskrift kostar några tecken och gör en stor skillnad för den som ska läsa.

## TL;DR

| Kod | Betyder | Exempel |
|-----|---------|---------|
| `\n` | Ny rad | `"Hej\nVärlden"` |
| `\t` | Tabulator | `"Kol1\tKol2"` |
| `\"` | Citattecken i strängen | `"Han sa \"hej\""` |
| `\\` | Bokstavligt backslash | `"C:\\Temp"` |
| `%,.2f` | Tal med tusentalsavskiljare, 2 decimaler | `1234.5` → `1 234,50` |
| `%.1f %%` | Decimal plus procenttecken (gör ×100 själv) | `15.75` → `15,8 %` |
| `NumberFormat.getCurrencyInstance` | Valuta enligt språkets regler | `1234.5` → `1 234,50 kr` |
