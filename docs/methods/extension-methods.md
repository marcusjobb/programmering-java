---
title: Utöka typer du inte äger
author: Marcus Ackre Medina
description: "Java har inga extension-metoder som C#. Här ser du alternativen: hjälpklasser med statiska metoder, default- och statiska metoder i interface, inpackning och Lombok."
parent: Metoder
nav_order: 90
---
# Utöka typer du inte äger

I C# kan du lägga till metoder på en befintlig typ med extension-metoder, så att `"anna@x.se".IsEmail()` ser ut som en metod på `string`. **Java har ingen sådan funktion.** Du kan inte lägga till en metod i `String`, och `String` är dessutom `final`, så du kan inte ens ärva från den. Det finns tre vanliga sätt att lösa samma problem, och ett fjärde för dig som använder Lombok.

## När du läst detta ska du kunna

- Skriva en hjälpklass med statiska metoder
- Förklara vad en `default`-metod i ett interface är
- Skriva en statisk metod i ett interface
- Välja mellan hjälpklass, default-metod och inpackning

## 1. Hjälpklass med statiska metoder

Det vanligaste sättet. Samla metoderna i en klass som inte går att instansiera, och anropa dem med klassnamnet:

```java
final class StringUtils {

    private StringUtils() {}   // ingen ska skapa objekt av den här

    static boolean isEmail(String value) {
        return value.contains("@") && value.contains(".");
    }
}

System.out.println(StringUtils.isEmail("anna@example.se"));
System.out.println(StringUtils.isEmail("anna"));
```

```text
true
false
```

Skillnaden mot C# är bara anropet: `StringUtils.isEmail(s)` i stället för `s.IsEmail()`. Det är mindre bekvämt att kedja, men tydligt: ingen undrar var metoden kommer ifrån. Se även [Statiska klasser och metoder](../oop/static-classes-and-methods.md).

## 2. default- och statiska metoder i interface

Äger du *interfacet* kan du lägga till metoder utan att bryta de klasser som redan implementerar det. En `default`-metod har en färdig kropp som alla implementationer ärver:

```java
interface Greeter {

    String name();

    default String greet() {          // färdig kropp, ärvs av alla
        return "Hej, " + name() + "!";
    }

    static Greeter of(String name) {  // statisk metod: anropas på interfacet
        return () -> name;
    }
}

Greeter g = Greeter.of("Anna");
System.out.println(g.greet());
```

```text
Hej, Anna!
```

Det är så Java själv "utökade" gamla interface utan att bryta all befintlig kod. `Comparator` fick till exempel `thenComparing` och `reversed` som default-metoder, och `Function` fick `andThen`, se [Lambda](lambda.md):

```java
List<String> names = new ArrayList<>(List.of("Zoe", "Adam", "Maja"));
names.sort(Comparator.comparing(String::length).thenComparing(Comparator.reverseOrder()));
System.out.println(names);
```

```text
[Zoe, Maja, Adam]
```

Det här liknar extension-metoder, men med en viktig skillnad: default-metoden måste ligga i interfacet av dess *författare*. Du kan inte lägga till en i `List` eller `Comparator` själv.

## 3. Packa in typen

Behöver du verkligen en metod "på" typen kan du packa in den i en egen klass som delegerar (dekorator):

```java
record Email(String value) {
    boolean isValid() {
        return value.contains("@") && value.contains(".");
    }
}

System.out.println(new Email("anna@example.se").isValid());
```

```text
true
```

Dessutom blir `Email` en egen typ, så kompilatorn hindrar dig från att skicka en vanlig textsträng där en adress krävs.

## 4. Lombok `@ExtensionMethod` (experimentellt)

Vill du ha *exakt* C#-känslan finns det en genväg: biblioteket Lombok har anteckningen `@ExtensionMethod`. Du skriver en vanlig hjälpklass med statiska metoder, och Lombok låter kompilatorn skriva om `text.isEmail()` till `StringExtensions.isEmail(text)`.

```java
public class StringExtensions {
    public static boolean isEmail(String text) {
        return text != null && text.contains("@") && text.contains(".");
    }
}
```

```java
import lombok.experimental.ExtensionMethod;

@ExtensionMethod(StringExtensions.class)
public class Program {
    public static void main(String[] args) {
        System.out.println("anna@example.se".isEmail());
        System.out.println("hej".isEmail());
    }
}
```

```text
true
false
```

Det är samma idé som i C#: den första parametern blir "this". Skillnaden är var det gäller. I C# räcker det med ett `using`, och metoden finns överallt. Här gäller den bara i den klass som har anteckningen.

Tänk på tre saker innan du använder den:

- **Den är märkt experimentell** och Lombok skriver själva att den ligger på "hold". Den ska inte tas bort, men den kommer inte att bli en fast del av biblioteket.
- **Verktygen hänger inte alltid med.** Lombok skriver att den påverkar Eclipse en del och att autokomplettering inte fungerar i NetBeans. Kolla att din IDE och ditt bygge klarar det innan du bygger kod på den. Jag har bara provkört kompilering med Maven och JDK 21.
- **Alla som läser koden måste känna till trucket.** `text.isEmail()` finns inte i `String`, och det syns inte i klassen om man inte ser anteckningen. På ett jobb med många utvecklare brukar en vanlig hjälpklass vara det som alla förstår direkt.

Det finns fler bibliotek som gör liknande saker (till exempel Manifold). Dem har jag inte kontrollerat här.

## Vilket när?

| Situation | Välj |
|-----------|------|
| Fristående hjälpmetod på typer du inte äger | Hjälpklass med `static` |
| Gemensamt beteende för alla som implementerar *ditt* interface | `default`-metod |
| Värdet har egna regler och borde vara en egen typ | Inpackning (record) |
| Du vill ha C#-känslan och teamet accepterar Lombok | `@ExtensionMethod` (experimentell) |

C# har även extension-properties och extension-indexerare. De saknar motsvarighet i Java, så de har ingen egen sida här.

## TL;DR

Java kan inte lägga till metoder i en befintlig klass. Använd en hjälpklass med statiska metoder, `default`/`static`-metoder i dina egna interface, eller packa in typen i en egen. Vill du ha C#-känslan finns Lombok `@ExtensionMethod`, men den är experimentell.

## Övning

🟢 Skriv en hjälpklass `NumberUtils` med en statisk `isEven(int)` och en privat konstruktor. Anropa den med 4 och 7.

<details>
<summary>Lösningsförslag</summary>

```java
public class NumberDemo {
    public static void main(String[] args) {
        System.out.println(NumberUtils.isEven(4));
        System.out.println(NumberUtils.isEven(7));
    }
}

final class NumberUtils {
    private NumberUtils() {}

    static boolean isEven(int n) {
        return n % 2 == 0;
    }
}
```

```text
true
false
```

</details>

## Nästa steg

[Testa dig själv](test-yourself.md)
