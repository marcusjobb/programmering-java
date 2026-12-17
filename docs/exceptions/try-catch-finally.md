---
title: Try, catch och finally
author: Marcus Ackre Medina
description: "finally är till för sådant som måste hända oavsett utfall. Dessutom: checked och unchecked exceptions i Java."
parent: Undantagshantering
nav_order: 10
---

# Try, catch och finally

## När du läst detta ska du kunna

- Fånga ett undantag med `try`/`catch`
- Förklara vad `finally` gör och när den körs
- Skilja på checked och unchecked exceptions
- Läsa `getMessage()` och stack trace från ett undantag
- Känna igen de vanligaste inbyggda exception-typerna

## Grundstrukturen

```java
try {
    int result = 10 / Integer.parseInt("0");
} catch (ArithmeticException e) {
    System.out.println("Kunde inte dela: " + e.getMessage());
} finally {
    System.out.println("Det här körs alltid.");
}
```

| Block | Kör när |
|---|---|
| `try` | Alltid, det är koden du faktiskt vill köra |
| `catch` | Bara om ett undantag av matchande typ kastades i `try` |
| `finally` | **Alltid**, oavsett om ett undantag kastades, fångades eller inte |

### Utskrift

```text
Kunde inte dela: / by zero
Det här körs alltid.
```

## Varför finally alltid körs

`finally` är till för sådant som måste hända oavsett utfall: stänga en fil, koppla ner en anslutning, frigöra en resurs. Även om `catch`-blocket kastar ett nytt undantag, eller om metoden gör `return` inifrån `try`, körs `finally` innan kontrollen lämnar metoden.

```java
static int f() {
    try {
        return 1;
    } finally {
        System.out.println("finally före return");
    }
}

System.out.println(f());
```

```text
finally före return
1
```

I praktiken skriver du sällan `finally` för att stänga resurser längre. Java har `try-with-resources`, som stänger filer och anslutningar automatiskt (se [Textfiler](../file-handling/text-files.md)), men mekaniken bakom är just `finally`.

## Flera catch-block

Du kan fånga olika exceptiontyper olika. Ordningen spelar roll: mer specifika typer måste komma **före** mer generella, annars fångar den generella allt och koden kompilerar inte ens.

```java
for (String input : new String[] {"abc", "0", "5"}) {
    try {
        int tal = Integer.parseInt(input);
        int result = 100 / tal;
        System.out.println(result);
    } catch (NumberFormatException e) {
        System.out.println("Det där var inte ett tal: " + e.getMessage());
    } catch (ArithmeticException e) {
        System.out.println("Kan inte dela med noll.");
    } catch (Exception e) {
        System.out.println("Något annat gick fel: " + e.getMessage());
    }
}
```

```text
Det där var inte ett tal: For input string: "abc"
Kan inte dela med noll.
20
```

`Exception` är en bred basklass: ett `catch (Exception e)` sist fångar nästan allt som inte matchat ett tidigare block.

### Flera typer i ett catch

Ska två olika undantag hanteras likadant kan de delas med `|` (multi-catch):

```java
try {
    Object s = "text";
    Integer i = (Integer) s;
} catch (ClassCastException | NullPointerException e) {
    System.out.println(e.getClass().getSimpleName());
}
```

```text
ClassCastException
```

## Checked och unchecked: det som är unikt för Java

Java delar in undantag i två familjer, och den indelningen finns inte i C#.

```text
Throwable
├── Error                    (JVM:en är i trubbel, fånga inte: OutOfMemoryError)
└── Exception
    ├── IOException, SQLException, ...   ← checked
    └── RuntimeException                 ← unchecked
        ├── NullPointerException
        ├── IllegalArgumentException
        └── ...
```

| | Checked | Unchecked |
|--|---------|-----------|
| Ärver från | `Exception` (men inte `RuntimeException`) | `RuntimeException` |
| Kompilatorn kräver hantering | **Ja**, `try`/`catch` eller `throws` | Nej |
| Typiskt för | Fel utanför ditt program: fil saknas, nätverk nere | Programmeringsfel: `null`, fel index, felaktigt argument |
| Exempel | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |

Använder du en metod som kan kasta ett checked undantag *måste* du göra något åt det. Antingen fångar du det:

```java
try {
    String line = readFirstLine("finns-inte.txt");
} catch (IOException e) {
    System.out.println(e.getClass().getName() + ": " + e.getMessage());
}
```

```text
java.io.FileNotFoundException: finns-inte.txt (No such file or directory)
```

eller så skickar du ansvaret vidare i metodens signatur med `throws`:

```java
static String readFirstLine(String path) throws IOException {
    try (var reader = new BufferedReader(new FileReader(path))) {
        return reader.readLine();
    }
}
```

Då måste den som anropar `readFirstLine` i sin tur fånga eller skicka vidare. Glömmer du det vägrar kompilatorn: *unreported exception IOException; must be caught or declared to be thrown*. Många gillar det och många hatar det. C# har ingenting liknande, och även i Java undviker moderna bibliotek ofta checked undantag.

## Vanliga inbyggda exceptions

| Exception | Kastas när |
|---|---|
| `NullPointerException` | Du anropar något på ett objekt som är `null` |
| `ArrayIndexOutOfBoundsException` | Du använder ett array-index utanför gränserna |
| `NumberFormatException` | `Integer.parseInt` (m.fl.) får text den inte kan tolka |
| `ArithmeticException` | Heltalsdivision med 0 |
| `ClassCastException` | Du castar till en typ objektet inte har |
| `IllegalArgumentException` | Ett argument hade ett otillåtet värde |
| `IllegalStateException` | Metoden anropades i fel tillstånd för objektet |
| `IOException` (checked) | Något gick fel vid in- eller utmatning |

Några av dem har meddelanden som är värda att känna igen:

```java
int[] a = new int[3];
a[5] = 1;   // ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 3
```

## Undantagsobjektet

Varje exception bär information om vad som gick fel:

```java
try {
    throw new IllegalStateException("bom");
} catch (Exception e) {
    System.out.println(e.getMessage());     // Kort, läsbar felbeskrivning
    System.out.println(e.getClass());       // Den exakta typen
    e.printStackTrace();                    // Hela anropskedjan, på felkanalen
}
```

```text
bom
class java.lang.IllegalStateException
```

`printStackTrace()` skriver ut var i koden felet uppstod, anrop för anrop. Den är ovärderlig vid felsökning, men i riktiga program loggar man hellre med ett loggbibliotek än skriver till skärmen.

Glöm inte att ett tomt `catch`-block är som att sätta tejp över varningslampan.

## TL;DR

`try` kör koden, `catch` fångar undantag av matchande typ (specifika före generella, `|` för flera), `finally` körs alltid. Checked exceptions (`IOException`) *måste* hanteras eller deklareras med `throws`, unchecked (`RuntimeException` och dess barn) behöver inte. Undantagsobjektet ger dig `getMessage()`, stack trace och den exakta typen.
