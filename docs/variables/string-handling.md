---
title: Stränghantering
author: Marcus Ackre Medina
description: "Strängar i Java är objekt av typen String. De är immutabla: du kan inte ändra en sträng, bara skapa en ny. Klassen har massor av metoder för att arbeta med text."
parent: Variabler
nav_order: 190
has_children: true
---
# Stränghantering

Ditt namn, ett lösenord, ett kärleksbrev: allt är strängar.

Det finns mycket roligt man kan göra med strängar och vi ska nu titta på några av dem. Strängar är trots allt ett av de vanligaste datatyperna i programmering. Delvis för att de gör data mer överskådligt för oss programmerare och delvis för att det är rätt kul :P

Att arbeta med strängar är mer än att bara skriva

```java
System.out.println("Läraren "+ name + " är " + age + " år gammal");
```

Men det gör koden ganska ful om vi ska vara ärliga, så nu ska vi kolla på hur vi kan göra det snyggare.

## När du läst detta ska du kunna

- Använda vanliga strängmetoder: `length`, `toUpperCase`, `toLowerCase`, `strip`, `replace`, `contains`, `startsWith`, `split`, `substring`
- Sätta ihop strängar med `+`, `String.format`/`formatted` och `StringBuilder`
- Skilja på `isEmpty` och `isBlank`, och veta när `null` är farligt
- Förstå vad immutabilitet betyder i praktiken, och varför strängar jämförs med `equals`

## Skapa strängar

```java
String greeting = "Hej världen";
String name = "Marcus";

// Konkatenering
String message = greeting + ", " + name + "!";
System.out.println(message);

// Mall med platshållare, se String.format
String formatted = "%s, %s!".formatted(greeting, name);
System.out.println(formatted);
```

```text
Hej världen, Marcus!
Hej världen, Marcus!
```

Java har ingen `$""`-interpolation som C#. I stället använder du `+`, [String.format](string-format.md) (eller kortformen `.formatted(...)`) eller [MessageFormat](message-format.md).

## Strängar är immutabla

En `String` kan inte ändras efter att den skapats. Alla metoder returnerar en **ny** sträng, och den gamla ligger kvar orörd:

```java
String s = "namn";
s.toUpperCase();          // ger "NAMN", men resultatet kastas bort
System.out.println(s);    // namn
s = s.toUpperCase();      // spara resultatet för att behålla det
```

Glöm inte att spara resultatet. `namn.toUpperCase();` ensam på en rad ändrar ingenting. Lurigt!

## Vanliga strängmetoder

```java
String text = "  Hej Världen  ";

System.out.println(text.length());          // 15
System.out.println(text.strip());           // "Hej Världen"
System.out.println(text.toUpperCase());     // "  HEJ VÄRLDEN  "
System.out.println(text.toLowerCase());     // "  hej världen  "
System.out.println(text.strip().length());  // 11
```

`strip()` tar bort whitespace i båda ändar. Det finns även en äldre `trim()`, som bara känner igen enklare mellanslag och styrtecken. Välj `strip()` i ny kod.

## Söka i strängar

```java
String text = "Java är ett roligt språk";

System.out.println(text.contains("roligt"));      // true
System.out.println(text.startsWith("Java"));      // true
System.out.println(text.endsWith("C#"));          // false
System.out.println(text.indexOf("ett"));          // 8
System.out.println(text.indexOf("finns inte"));   // -1
```

## Ersätta och dela

```java
String sentence = "katten satt på mattan";
System.out.println(sentence.replace("katten", "hunden"));   // hunden satt på mattan

String csv = "Anna,Björn,Clara";
for (String part : csv.split(",")) {
    System.out.println(part);
}
```

```text
hunden satt på mattan
Anna
Björn
Clara
```

## Plocka ut delar

```java
String text = "Hej världen";

System.out.println(text.substring(4));       // världen
System.out.println(text.substring(4, 7));    // vär (slutet är exklusivt)
System.out.println(text.charAt(0));          // H
```

I `substring(start, slut)` räknas tecknet på `slut` inte med. Första tecknet har index 0.

## Kontrollera tomma strängar

```java
String a = "";
String b = "   ";
String c = null;

System.out.println(a.isEmpty());   // true
System.out.println(b.isEmpty());   // false, innehåller mellanslag
System.out.println(b.isBlank());   // true, bara whitespace
System.out.println(c == null || c.isEmpty());   // true
```

Java har ingen `IsNullOrEmpty` som C#. Anropar du `c.isEmpty()` på en `null` får du `NullPointerException`, så kolla `c == null` först.

## Jämför med equals, inte ==

`==` jämför om det är **samma objekt**, inte om texten är lika. Två strängar med samma innehåll kan vara olika objekt:

```java
System.out.println("Hej" == new String("Hej"));        // false
System.out.println("Hej".equals(new String("Hej")));   // true
```

Använd alltid `equals` (eller `equalsIgnoreCase`) för att jämföra text. Skriv gärna den säkra formen `"Hej".equals(input)`, som inte kraschar om `input` är `null`.

## StringBuilder — för många sammanslagningar

Eftersom `String` är immutabel skapar varje `+` ett nytt objekt. Vid hundratals sammanslagningar i en loop är [`StringBuilder`](stringbuilder.md) mer effektivt:

```java
StringBuilder sb = new StringBuilder();

for (int i = 1; i <= 5; i++) {
    sb.append("Rad ").append(i).append("\n");
}

System.out.print(sb.toString());
```

```text
Rad 1
Rad 2
Rad 3
Rad 4
Rad 5
```

## Vanliga metoder — snabbreferens

| Metod | Vad den gör |
|-------|-------------|
| `.length()` | Antal tecken |
| `.strip()` / `.stripLeading()` / `.stripTrailing()` | Ta bort whitespace |
| `.toUpperCase()` / `.toLowerCase()` | Ändra skiftläge |
| `.contains(s)` | Finns delsträngen? |
| `.startsWith(s)` / `.endsWith(s)` | Börjar/slutar med? |
| `.indexOf(s)` | Positionen för första förekomsten (−1 om inte hittad) |
| `.replace(old, new)` | Ersätt alla förekomster |
| `.split(regex)` | Dela upp till array |
| `.substring(start)` | Del från position |
| `.isEmpty()` | Längd 0? |
| `.isBlank()` | Tom eller bara mellanslag? |
| `.equals(s)` | Samma text? |

## Escape-sekvenser

Escape-sekvenser skrivs med `\` inuti en sträng och representerar specialtecken:

| Sekvens | Tecken | Användning |
|---------|--------|-----------|
| `\n` | Radbrytning | Ny rad |
| `\t` | Tabb | Indragning |
| `\r` | Vagnretur | Windows radslut (ofta `\r\n`) |
| `\\` | Backslash | Filsökvägar |
| `\"` | Citattecken | Inuti en `""`-sträng |
| `\u001B` | ESC (ASCII 27) | ANSI-terminalkoder |

Java har ingen `\e` som C#. ESC-tecknet skriver du som `\u001B`, och med det kan du färga text i terminalen:

```java
System.out.println("\u001B[32mGrön text\u001B[0m");   // grön
System.out.println("\u001B[31mRöd text\u001B[0m");    // röd
```

ANSI-koder har formen `ESC[<kod>m`, och `ESC[0m` återställer standardfärgen. De fungerar i moderna terminaler (Windows Terminal, VS Code, macOS Terminal).

Behöver du många rader eller citattecken är ett **textblock** (`"""`, sedan Java 15) enklare än escape-sekvenser, se [Raw strings](raw-strings.md).

## TL;DR

Strängar är immutabla: metoder returnerar alltid en ny sträng. Jämför text med `equals`, inte `==`. Använd `String.format` eller `formatted` för läsbara strängar, och `StringBuilder` om du sätter ihop många strängar i en loop.
