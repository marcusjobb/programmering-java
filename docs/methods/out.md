---
title: Returnera flera värden (out finns inte)
author: Marcus Ackre Medina
description: "Java har varken out eller ref. Här lär du dig varför, och hur du i stället returnerar flera värden med en record, ger TryParse-svar med Optional och byter plats på värden."
parent: Metoder
nav_order: 50
---
# Returnera flera värden: `out` och `ref` finns inte i Java

I C# kan en metod skicka tillbaka extra värden genom `out`-parametrar, och `ref` låter en metod ändra anroparens variabel. Java har inget av dem. Det är en medveten avgränsning: i Java är alla parametrar kopior (se [Värde- och referenstyper](value-and-reference-types.md)), så en metod kan aldrig skriva till anroparens variabel. Behöver du få tillbaka flera saker returnerar du dem som **ett** objekt.

## När du läst detta ska du kunna

- Förklara varför Java saknar `out` och `ref`
- Returnera flera värden med en `record`
- Skriva en `tryParse`-liknande metod med `Optional`
- Byta plats på två värden utan `ref`
- Välja rätt alternativ för rätt situation

## En record: flera värden, ett returvärde

Vi vill läsa ut latitud och longitud ur en text som `"57.7,11.9"`. Två svar från en metod, alltså. Samla dem i en `record`, en liten oföränderlig typ som skapas på en rad:

```java
record Coordinate(double latitude, double longitude) {}

static Coordinate parseCoordinate(String input) {
    String[] parts = input.split(",");
    return new Coordinate(Double.parseDouble(parts[0]), Double.parseDouble(parts[1]));
}

Coordinate c = parseCoordinate("57.7,11.9");
System.out.println("Lat: " + c.latitude() + ", Lon: " + c.longitude());
System.out.println(c);
```

```text
Lat: 57.7, Lon: 11.9
Coordinate[latitude=57.7, longitude=11.9]
```

Det är bättre än `out`: svaren har namn (`latitude`, inte "den första"), du får `toString()`, `equals()` och `hashCode()` gratis, och typen går att återanvända. Vill du plocka isär den direkt kan du göra det med ett *record pattern*:

```java
if (c instanceof Coordinate(double lat, double lon)) {
    System.out.println(lat + " / " + lon);
}
```

```text
57.7 / 11.9
```

Skapa gärna typen precis intill metoden. En record som bara används av en enda metod kan ligga som en nästlad typ i samma klass.

## tryParse: lyckades det?

I C# är `int.TryParse(text, out number)` det klassiska `out`-mönstret: ett `bool` som säger om det gick, och värdet i `out`-parametern. Javas `Integer.parseInt` har ingen sådan variant. Den kastar `NumberFormatException` om texten inte är ett heltal. Vill du ha samma bekväma stil skriver du en egen metod som returnerar en `Optional`, en behållare som antingen innehåller ett värde eller är tom:

```java
static Optional<Integer> tryParseInt(String input) {
    try {
        return Optional.of(Integer.parseInt(input));
    } catch (NumberFormatException e) {
        return Optional.empty();
    }
}

System.out.println(tryParseInt("42").map(n -> "Du angav: " + n)
        .orElse("Det där var inte ett heltal."));
System.out.println(tryParseInt("hej").map(n -> "Du angav: " + n)
        .orElse("Det där var inte ett heltal."));
```

```text
Du angav: 42
Det där var inte ett heltal.
```

Vill du bara veta *om* det gick använder du `isPresent()`:

```java
if (tryParseInt("42").isPresent()) {
    System.out.println("Det var ett giltigt heltal.");
}
```

```text
Det var ett giltigt heltal.
```

`Optional` används på samma sätt av andra delar av Java, till exempel `stream.findFirst()` och `Map.get` när du lindar in svaret med `Optional.ofNullable(map.get(key))`. Använd den för **returvärden**, inte för fält och parametrar.

## Byta plats på två värden

I C# skriver man `Swap(ref a, ref b)`. I Java går det inte att skriva en metod som byter två *variabler*, men det är sällan det du egentligen behöver. Behöver du ett par omkastat returnerar du ett nytt par:

```java
record Pair(int first, int second) {}

static Pair swap(Pair p) {
    return new Pair(p.second(), p.first());
}

Pair s = new Pair(3, 7);
s = swap(s);
System.out.println("x=" + s.first() + ", y=" + s.second());
```

```text
x=7, y=3
```

Och byter du bara två lokala variabler gör du det på plats med en temporär variabel. Det behövs ingen metod alls:

```java
int x = 3;
int y = 7;
int temp = x;
x = y;
y = temp;
```

## Fuskvägen: en array som behållare

Ibland ser man en array med ett enda element användas som "out-parameter", eftersom en array är ett objekt vars innehåll metoden *kan* ändra:

```java
static void minAndMax(int[] values, int[] minOut, int[] maxOut) {
    // ... fyller minOut[0] och maxOut[0]
}
```

Det fungerar, men det är precis den sorts kod som `out` gjorde svårläst i C#: osynliga sidoeffekter och oklart vad som är in- och vad som är utdata. Använd en record i stället:

```java
record MinMax(int min, int max) {

    static MinMax of(int[] values) {
        int min = values[0];
        int max = values[0];
        for (int v : values) {
            min = Math.min(min, v);
            max = Math.max(max, v);
        }
        return new MinMax(min, max);
    }
}

System.out.println(MinMax.of(new int[] {4, 9, 1, 7}));
```

```text
MinMax[min=1, max=9]
```

## Vilket alternativ när?

| Situation | Välj |
|-----------|------|
| Ett värde att returnera | Vanligt returvärde |
| Lyckades/misslyckades + ett värde | `Optional<T>` |
| Flera värden som hör ihop | En `record` |
| Möjligen inget svar | `Optional<T>` (aldrig `null` som signal) |
| Ändra anroparens variabel | Går inte: returnera ett nytt värde och tilldela |

La du märke till att `tryParseInt` aldrig kraschar? Den rycker på axlarna och säger "tomt".

## TL;DR

Java har inga `out`/`ref`-parametrar eftersom alla argument är kopior. Flera värden returnerar du som en `record`, ett "kanske-svar" som en `Optional`, och en omkastning som ett nytt värde.

## Övning

🟢 Skriv `static MinMax minMax(int[] values)` som returnerar både minsta och största värdet som en `record MinMax(int min, int max)`. Skriv ut resultatet för `{4, 9, 1, 7}`.

<details>
<summary>Lösningsförslag</summary>

```java
public class MinMaxDemo {

    record MinMax(int min, int max) {}

    static MinMax minMax(int[] values) {
        int min = values[0];
        int max = values[0];
        for (int v : values) {
            if (v < min) min = v;
            if (v > max) max = v;
        }
        return new MinMax(min, max);
    }

    public static void main(String[] args) {
        MinMax result = minMax(new int[] {4, 9, 1, 7});
        System.out.println("Min: " + result.min() + ", Max: " + result.max());
    }
}
```

```text
Min: 1, Max: 9
```

</details>

## Nästa steg

[params (varargs)](params.md) · [Lambda](lambda.md) · [Testa dig själv](test-yourself.md)
