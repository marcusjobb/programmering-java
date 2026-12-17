---
title: Regex
author: Marcus Ackre Medina
description: "Regex (reguljära uttryck) är ett mini-språk för att beskriva textmönster. I Java används Pattern och Matcher."
parent: Variabler
nav_order: 260
---
# Regex

Regex (regular expressions, reguljära uttryck) är ett mini-språk för att beskriva textmönster: "en sträng som börjar med tre siffror, följt av ett bindestreck" i stället för att skriva logiken för hand med `substring` och `if`-satser.

## När du läst detta ska du kunna

- Testa om en sträng matchar ett mönster med `matches`
- Plocka ut delar av en matchning med grupper
- Hitta alla matchningar med `find`
- Ersätta text som matchar ett mönster

## Grunderna

```java
boolean isPostcode = "412 63".matches("\\d{3}\\s?\\d{2}");
System.out.println(isPostcode);   // true
```

```text
true
```

I Java finns ingen verbatim-sträng som C#:s `@"..."`. Varje bakåtstreck i mönstret måste därför skrivas dubbelt, `\\d` i stället för `\d`, eftersom Java först tolkar `\` som escape-tecken i själva strängen. Det är det mest klassiska regex-misstaget i Java. Ett [textblock](raw-strings.md) hjälper inte, där gäller samma regel.

`String.matches` kräver att **hela** strängen matchar, så `^` och `$` behövs inte. Vill du hitta mönstret någonstans inne i texten använder du `find`, se nedan.

| Symbol | Betyder |
|---|---|
| `\d` | En siffra |
| `\w` | En bokstav, siffra eller understreck |
| `\s` | Whitespace (mellanslag, tab) |
| `.` | Vilket tecken som helst |
| `^` / `$` | Start / slut på strängen |
| `*` / `+` | Noll eller fler / en eller fler av föregående |
| `{3}` | Exakt 3 av föregående |
| `?` | Noll eller en av föregående (gör föregående valfritt) |

(Skriv varje rad ovan med dubbla bakåtstreck när du skriver den i Java-kod.)

## Pattern och Matcher

För allt utom en enkel ja/nej-fråga använder du två klasser i `java.util.regex`: `Pattern` (mönstret, kompilerat) och `Matcher` (en körning mot en text).

```java
import java.util.regex.*;

Matcher m = Pattern.compile("^(\\d{4})-(\\d{2})-(\\d{2})$").matcher("2026-09-24");

if (m.matches()) {
    System.out.println(m.group(1));   // 2026
    System.out.println(m.group(2));   // 09
    System.out.println(m.group(3));   // 24
}
```

```text
2026
09
24
```

`group(0)` är hela matchningen, `group(1)` första parentesen och så vidare. Namngivna grupper är mycket läsbarare än att räkna parenteser:

```java
Matcher n = Pattern.compile("^(?<year>\\d{4})-(?<month>\\d{2})-(?<day>\\d{2})$")
                   .matcher("2026-09-24");

if (n.matches()) {
    System.out.println(n.group("year"));    // 2026
    System.out.println(n.group("month"));   // 09
}
```

```text
2026
09
```

## Hitta alla matchningar

`find()` letar efter nästa matchning varje gång du anropar den:

```java
String text = "Kontakta oss på info@example.com eller support@example.com";
Matcher e = Pattern.compile("[\\w.+-]+@[\\w-]+\\.[\\w.-]+").matcher(text);

while (e.find()) {
    System.out.println(e.group());
}
```

```text
info@example.com
support@example.com
```

Vill du ha alla som en lista går det med strömmar: `matcher.results().map(MatchResult::group).toList()`.

## Ersätta text

```java
String masked = "Mitt telefonnummer är 070-1234567".replaceAll("\\d", "*");
System.out.println(masked);
```

```text
Mitt telefonnummer är ***-*******
```

`replaceAll` använder alltid regex. Vill du byta en bokstavlig text, till exempel en punkt, använd `replace` som *inte* tolkar mönster, annars matchar `.` vilket tecken som helst.

## Prestanda: kompilera mönstret en gång

`"text".matches(mönster)` kompilerar om mönstret vid varje anrop. För ett regex som körs ofta, spara det färdigkompilerade `Pattern` i en konstant:

```java
private static final Pattern POSTCODE = Pattern.compile("^\\d{3}\\s?\\d{2}$");

boolean isValid = POSTCODE.matcher("412 63").matches();
```

`Pattern` är trådsäker och kan delas fritt. `Matcher` är det inte, så skapa en ny för varje text.

## Bokstavlig text i ett mönster

Ska användaren få söka på något som innehåller `.` eller `(` utan att det tolkas som regex? Använd `Pattern.quote`:

```java
System.out.println(Pattern.matches("1.5", "1x5"));                  // true, punkten matchar x
System.out.println(Pattern.matches(Pattern.quote("1.5"), "1x5"));   // false
```

```text
true
false
```

Ett mönster med fel i, som `"(oj"`, ger `PatternSyntaxException` när du kompilerar det (meddelandet blir "Unclosed group").

Ser mönstret ut som om någon somnat på tangentbordet? Ta det en bit i taget. Ingen läser regex i ett svep.

## TL;DR

`str.matches("...")` för en enkel kontroll (hela strängen), `Pattern.compile(...).matcher(text)` med `matches`/`find` och `group` för att plocka ut delar, `replaceAll` för att byta ut. Skriv `\\d` i Java-strängar, och spara `Pattern` i en `static final` när det används ofta.
