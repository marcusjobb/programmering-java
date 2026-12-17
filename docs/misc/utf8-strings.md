---
title: "UTF-8 och bytes"
description: "Hur Java-strängar blir bytes: getBytes med StandardCharsets.UTF_8, tecken mot bytes och vad som händer när teckenkodningen blir fel."
parent: "Övrigt"
nav_order: 100
---

# UTF-8 och bytes

> **Ninjastoff.** Du behöver det när du skickar text över nätverk, skriver filer eller pratar med andra system. I vanlig applikationskod sköter biblioteken det åt dig, tills de inte gör det.

C# har ett `u8`-suffix för att få en sträng som UTF-8-bytes direkt i kompilatorn. Java har ingen motsvarighet till det, och behöver det inte på samma sätt. Men frågan bakom är densamma: en `String` är text, och nätverk och filer pratar bytes. Hur gör man om det ena till det andra?

## Tecken är inte bytes

I Java är en `String` text som kan vara vad som helst. När den ska ut ur programmet måste den **kodas** till bytes, och då måste du välja teckenkodning. HTTP, JSON och de flesta protokoll använder UTF-8.

```java
String s = "Hej på dig åäö €";
byte[] utf8 = s.getBytes(StandardCharsets.UTF_8);
byte[] latin1 = s.replace("€", "E").getBytes(StandardCharsets.ISO_8859_1);

System.out.println("tecken: " + s.length());
System.out.println("UTF-8-bytes: " + utf8.length);
System.out.println("Latin-1-bytes: " + latin1.length);
```

```
tecken: 16
UTF-8-bytes: 22
Latin-1-bytes: 16
```

I Latin-1 tar varje tecken en byte. I UTF-8 tar `å`, `ä` och `ö` två bytes var och `€` tre. 16 tecken blev 22 bytes.

```java
System.out.println(Arrays.toString("å".getBytes(StandardCharsets.UTF_8)));
System.out.println(Arrays.toString("€".getBytes(StandardCharsets.UTF_8)));
```

```
[-61, -91]
[-30, -126, -84]
```

Bytes i Java är tecknade, därför de negativa talen. Bitarna är desamma.

## Använd alltid StandardCharsets

`getBytes()` utan argument använder datorns standardkodning. Då beter sig programmet olika på olika datorer, och du får en bugg som bara finns hos kunden. Skriv ut kodningen, alltid:

```java
byte[] header = "Content-Type: application/json".getBytes(StandardCharsets.UTF_8);
System.out.println(header.length);   // 30
```

Konstanterna i `StandardCharsets` kastar dessutom inget kontrollerat undantag, till skillnad från `getBytes("UTF-8")` med en text.

## Tillbaka till text

Samma kodning åt andra hållet:

```java
String back = new String(utf8, StandardCharsets.UTF_8);
System.out.println(back.equals(s));   // true
```

Läser du med fel kodning blir det mojibake, den klassiska rotsoppan:

```java
byte[] b = "åäö".getBytes(StandardCharsets.UTF_8);
System.out.println(new String(b, StandardCharsets.ISO_8859_1));   // Ã¥Ã¤Ã¶
System.out.println(new String(b, StandardCharsets.UTF_8));        // åäö
```

Ser du `Ã¥` där det borde stå `å` har någon läst UTF-8 som Latin-1.

## length() räknar inte alltid tecken

`String.length()` räknar `char`-enheter (UTF-16), inte det du ser som tecken. En emoji är en kodpunkt men två `char`:

```java
String emoji = "😀";
System.out.println(emoji.length());                                    // 2
System.out.println(emoji.codePointCount(0, emoji.length()));           // 1
System.out.println(emoji.getBytes(StandardCharsets.UTF_8).length);     // 4
```

Utskrift: `2 1 4`. Tre olika svar på frågan "hur lång är strängen?", och alla är rätt beroende på vad du menar.

## Textblock och bytes

Ska du skicka en JSON-mall kan du kombinera textblock med `getBytes`:

```java
byte[] json = """
    {"ok":true}""".getBytes(StandardCharsets.UTF_8);
System.out.println(json.length);   // 11
```

Till skillnad från C#:s `u8` görs omvandlingen när programmet körs, och varje anrop skapar en ny array. Ska du skicka samma header många gånger: spara arrayen i en `static final byte[]`.

## Jämförelse med C#

| | C# | Java |
|---|---|---|
| Strängtyp internt | UTF-16 | UTF-16 (med komprimering till Latin-1 när det går) |
| Sträng till UTF-8 | `"text"u8` eller `Encoding.UTF8.GetBytes` | `getBytes(StandardCharsets.UTF_8)` |
| Allokering | `u8` ingen, `GetBytes` ja | Alltid en ny `byte[]` |

## TL;DR

- Text blir bytes med `getBytes(StandardCharsets.UTF_8)` och tillbaka med `new String(bytes, StandardCharsets.UTF_8)`.
- Ange alltid kodningen. Lita aldrig på datorns standard.
- `length()` är inte antal bytes och inte alltid antal tecken.
- Ser du `Ã¥` är kodningen fel någonstans.
