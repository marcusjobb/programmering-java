---
title: double och float
description: "Varför ger 0.1 + 0.2 inte riktigt 0,3? Double och float lagrar decimaltal som flyttal, och det har sina konsekvenser."
author: Marcus Ackre Medina
parent: Variabler
nav_order: 110
---
# double och float

Hur lagrar en dator 3,14? Och varför ger `0.1 + 0.2` inte riktigt 0,3? Java har två typer för decimaltal med flyttalsrepresentation: `double` och `float`. De finns både som primitiva typer och som wrapper-klasser (`Double` och `Float`).

## När du läst detta ska du kunna

- Skilja mellan `double` och `float`, och mellan primitiv typ och wrapper-klass.
- Välja rätt typ för uppgiften.
- Skriva `float`-litteraler rätt, med `f` efter talet.
- Veta när du i stället ska ta `BigDecimal` (se [Decimal](decimal.md)).

## TL;DR

`double` är 64 bitar och standardvalet för decimaltal. `float` är 32 bitar, tar halva minnet och har lägre precision. Båda är binära flyttal och kan ge små avrundningsfel. Gäller det pengar, ta `BigDecimal`.

## Primitiv typ och wrapper-klass

`double` med litet d är den primitiva typen. Den är snabb, tar 8 byte och har inga metoder. `Double` med stort D är klassen som omsluter en `double` (en *wrapper*). Den behövs när du ska ha tal i en samling, till exempel `List<Double>`, eller när värdet får vara `null`. Java konverterar automatiskt mellan dem (*autoboxing*), men varje konvertering kostar lite prestanda. För beräkningar, välj den primitiva typen.

Samma sak gäller `float` och `Float`.

## double och float: skillnaden

| | `float` | `double` |
| --- | --- | --- |
| Storlek | 32 bitar | 64 bitar |
| Precision | ca 7 signifikanta siffror | ca 15–16 signifikanta siffror |
| Litteral | `3.14f` | `3.14` |
| Används till | grafik, stora datamängder där minne är knappt | nästan allt annat |

Ett decimaltal som `3.14` utan suffix är alltid en `double`. Vill du ha en `float` måste du skriva `f` efter talet, annars säger kompilatorn ifrån:

```java
float ok = 3.14f;
// float fel = 3.14;   // kompilerar inte: double går inte att stoppa i en float utan cast
```

## Exempelkod: float och double

```java
public class FloatDoubleExample {
    public static void main(String[] args) {
        float floatNumber = 3.14f;
        double doubleNumber = 3.14;
        float goat = 13.37f;

        System.out.println("Float number: " + floatNumber);
        System.out.println("Double number: " + doubleNumber);
        System.out.println("Goat: " + goat + "!!!");
    }
}
```

## Wrapper-klassen i en berättelse

Anta att du bygger ett litet program som räknar ut en månadsbetalning. Med den primitiva typen blir det kort och snabbt:

```java
public class LoanCalculator {
    public static void main(String[] args) {
        double loanAmount = 10000;
        double interestRate = 0.05;

        double monthlyPayment = loanAmount * interestRate / 12;
        System.out.println("Monthly Payment: " + monthlyPayment);
    }
}
```

Skriv `Double loanAmount = 10000.0;` om du behöver wrapper-klassen. Undvik `new Double(10000)`: konstruktorn är utfasad. Använd `Double.valueOf(10000)` eller bara autoboxing.

## Avrundningsfel

Både `double` och `float` lagrar tal binärt, och många decimaltal går inte att skriva exakt i binärt, på samma sätt som 1/3 inte går att skriva exakt i decimaltal. Testa `0.1 + 0.2` och titta noga. Lurigt, eller hur?

```java
System.out.println(0.1 + 0.2);        // 0.30000000000000004
System.out.println(0.1f + 0.2f);      // 0.3 (float avrundar bort felet, men har lägre precision)
```

Jämför därför aldrig flyttal med `==`. Kontrollera att skillnaden är tillräckligt liten i stället. Och för pengar: använd `BigDecimal`.

## Fördelar och begränsningar

- **double:** hög precision och stort värdeområde. Tar dubbelt så mycket minne som `float`.
- **float:** liten och snabb att flytta runt, men avrundningsfel märks tidigare.
- **Wrapper-klasserna:** går att lägga i samlingar och kan vara `null`, men kostar minne och prestanda.

## Termer

| Term | Förklaring |
| --- | --- |
| double | Primitiv typ för 64-bitars flyttal. Standardtypen för decimaltal. |
| float | Primitiv typ för 32-bitars flyttal. Kräver `f` efter litteralen. |
| Double / Float | Wrapper-klasser som omsluter de primitiva typerna. |
| Flyttal | Decimaltal lagrade binärt med mantissa och exponent. |
| Autoboxing | Automatisk konvertering mellan primitiv typ och wrapper-klass. |
| Avrundningsfel | Små avvikelser som uppstår när ett tal inte går att lagra exakt. |

## Slutsats

Till vardags räcker `double`. Välj `float` när minnet är knappt och precisionen inte är viktig, och `BigDecimal` när det gäller pengar.

## Obligatorisk dad joke

Varför programmerar inte programmerare på stranden?

För att de inte gillar "sandboxar"!

*Det förklarar varför Anakin Skywalker inte gillade sand...*
