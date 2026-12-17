---
title: Heltal
author: Marcus Ackre Medina
description: "byte, short, int och long: samma idé (ett heltal, inga decimaler) i olika storlekar."
parent: Variabler
nav_order: 60
---
# Heltal

Java har inte bara `int`. Det finns en hel familj av heltalstyper, och skillnaden mellan dem är hur mycket minne varje värde tar och därmed hur stort eller litet talet får bli.

## De vanliga typerna

| Typ | Storlek | Minsta värde | Största värde |
|---|---|---|---|
| `byte` | 1 byte | -128 | 127 |
| `short` | 2 byte | -32 768 | 32 767 |
| `int` | 4 byte | -2 147 483 648 | 2 147 483 647 |
| `long` | 8 byte | -9 223 372 036 854 775 808 | 9 223 372 036 854 775 807 |

Java har **inga osignerade** heltalstyper som C#:s `uint` och `ulong`. Alla heltal har tecken. (Typen `char` är tekniskt ett osignerat 16-bitarstal, men den är till för tecken, inte för räkning.) Behöver du osignerat finns hjälpmetoder som `Integer.toUnsignedString`.

Läs mer om varje typ: [Integer](integer.md), [Long](long.md) och [Byte och Short](byte-short.md).

```java
int score = 1500;               // det vanliga valet för vardagliga heltal
byte age = 34;                  // känt litet intervall, sparar minne i stora datamängder
long population = 8_200_000_000L; // större än int rymmer, observera L på slutet
```

Understreck i talkonstanter (`8_200_000_000L`) är bara läsbarhet. Kompilatorn ignorerar dem. Suffixet `L` krävs, annars försöker Java tolka talet som en `int` och protesterar att det är för stort.

## Varför inte alltid long, för säkerhets skull?

Det skulle fungera, men `int` räcker för nästan allt du kommer att skriva (upp till ca 2,1 miljarder) och tar hälften så mycket minne. Använd den typ som täcker ditt behov. Det är standardpraxis, inte en optimering du behöver jaga i förväg.

## Overflow: vad händer vid gränsen?

Ett heltal kan inte bli större än sin typs maxvärde. Går du över gränsen "wrappar" värdet runt till motsatt ände, tyst och utan varning:

```java
int max = Integer.MAX_VALUE;     // 2147483647
System.out.println(max + 1);     // -2147483648, hoppade till minsta värdet!
```

```text
-2147483648
```

Det kallas **overflow**, och det är en förrädisk buggkälla eftersom koden kompilerar och kör helt normalt. Den ger bara fel svar. Ett känt exempel är buggen "Nuclear Gandhi" i spelet *Civilization*: aggressiviteten lagrades som ett litet heltal utan tecken (0–255), och när ett fredsavtal sänkte värdet under 0 wrappade det runt till 255. Den mest fredliga ledaren blev den mest krigslystna. Samma sak sker med Javas `byte`, fast runt -128 och 127:

```java
byte nuclear = 1;
nuclear -= 2;
System.out.println(nuclear);   // -1, i Java går byte åt båda hållen
byte b = (byte) 200;
System.out.println(b);         // -56, 200 ryms inte i en byte
```

```text
-1
-56
```

Vill du att Java ska skrika i stället för att wrappa tyst, använd `Math.addExact`, `Math.multiplyExact` och deras kusiner:

```java
int max = Integer.MAX_VALUE;
try {
    Math.addExact(max, 1);
} catch (ArithmeticException e) {
    System.out.println(e.getMessage());
}
```

```text
integer overflow
```

Där C# har ett `checked`-block har Java alltså metoder. Bra när du vill upptäcka buggen direkt, inte sex månader senare i produktion.

## Heltalsdivision: en vanlig fälla

```java
int a = 7;
int b = 2;
System.out.println(a / b);             // 3, inte 3.5!

double result = (double) a / b;
System.out.println(result);            // 3.5
```

```text
3
3.5
```

Delar du två heltal med `/` får du ett heltal tillbaka. Decimaldelen trunkeras bort, den avrundas inte. Vill du ha ett exakt svar måste minst en av operanderna vara ett decimaltal, därav castningen.

Tänk bilens vägmätare: slår den i taket så börjar den om. Lurigt om det är ditt saldo.

## Obligatorisk dad-joke

Varför blev `byte` orolig inför sin 128:e födelsedag?

Den visste inte om den skulle överleva till -128.
