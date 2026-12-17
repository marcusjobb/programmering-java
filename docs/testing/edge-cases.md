---
title: Vad kan gå fel?
description: "En metod som fungerar med vanliga värden är inte färdig. Här är checklistan för null, tomma värden, gränser och dåliga indata, och hur du gör dem till tester."
parent: Testa din kod
nav_order: 25
---

# Vad kan gå fel?

En metod som fungerar med "vanliga" värden är inte färdig. Den är färdig när du vet vad som händer med **de ovanliga**. Tomten lär sig det varje julafton: en spindel dyker upp, och den dyker alltid upp i en bil som ingen hade kollat.

Frågan du ställer till varje metod är alltid densamma:

> **Vad kan jag skicka in som får den att gå sönder?**

Arbetsgången är sedan: metod, vad kan gå fel, rött test, patch, grönt.

## När du läst detta ska du kunna

- Gå igenom en metods parametrar med en checklista.
- Välja testvärden på båda sidor om en gräns.
- Skriva en vakt (guard clause) som stoppar dåliga värden.
- Testa att rätt fel kastas med `assertThrows`.

## TL;DR

- Gå igenom varje parameter, en i taget: `null`, tomt, noll, negativt, för stort.
- Testa på båda sidor om varje gräns. Det är där `>` blir `>=` utan att någon märker det.
- Bestäm hur dåliga värden ska besvaras: kasta fel, returnera "nej" eller returnera ett tomt värde.
- Testet skriver ner ditt beslut.

---

## Checklistan

| Typ | Testa alltid |
|---|---|
| `String` | `null`, `""`, `"   "` (bara mellanslag), konstig text |
| array eller lista | `null`, tom lista, för kort lista, index `-1` |
| tal | `0`, negativt, väldigt stort, exakt på en gräns |
| text som ska bli tal | bokstäver, decimaler, tom text, för stort tal |

## Gränsvärden: där regeln slår på

Har metoden en regel som "minst 2 tecken" eller "över 40 timmar är övertid" ska du testa **på varje sida om gränsen**:

| Regel | Testa |
|---|---|
| minst 2 tecken | `"X"` (1 tecken) och `"Bo"` (2 tecken) |
| över 40 timmar är övertid | `40` och `41` |
| ålder 0–17 | `-1`, `0`, `17` och `18` |

Ett test mitt i intervallet, som `35` eller `38` timmar, fångar ingenting som `0` och `40` inte redan fångar. Felen bor vid gränsen.

## Vakter (guard clauses)

En **vakt** är en `if` allra först i metoden som stoppar dåliga värden innan de gör skada. Här en metod som avgör om ett barnnamn är giltigt, och testerna för den:

```java
public static boolean isValidChildName(String name) {
    if (name == null || name.isBlank()) {
        return false;
    }

    return name.strip().length() >= 2;
}
```

```java
@ParameterizedTest
@NullAndEmptySource
@ValueSource(strings = {"   ", "X"})
void isValidChildNameRefusesBadNames(String name) {
    assertFalse(ChildNames.isValidChildName(name));
}

@Test
void isValidChildNameAcceptsTwoLetters() {
    assertTrue(ChildNames.isValidChildName("Bo"));
}
```

Tre saker att lägga märke till:

- Java har ingen typ som säger ärligt att `null` kan komma in, så vakten måste skrivas ut. `String` kan alltid vara `null`.
- `name.isBlank()` fångar `""` och `"   "` på en gång. `name.isEmpty()` fångar inte mellanslag.
- Vakten kommer **före** `.strip()`. Annars kraschar det på `null` med en `NullPointerException`.

`@NullAndEmptySource` skickar in `null` och `""` åt dig, och `@ValueSource` lägger till resten. Det blir fyra testfall av en bit kod, och varje fall motsvarar en rad i checklistan. Det giltiga namnet får ett eget test, så att varje test svarar på en enda fråga.

## Tre sätt att svara på dåliga värden

| Sätt | När | Exempel |
|---|---|---|
| **Kasta ett tydligt fel** | Anroparen har gjort fel och ska få veta det | `IllegalArgumentException` när antalet renar är `0` |
| **Returnera ett "nej"** | Dåliga värden är en förväntad sak | `false` från `isValidChildName` |
| **Returnera ett tomt värde** | Texten kanske inte går att göra om till ett tal | `OptionalInt.empty()` när texten inte är en ålder |

Det är du som bestämmer vilket, och testet skriver ner beslutet. Att kasta ett eget fel *är* att hantera felet: du säger vad som är fel, i stället för att låta koden krascha djupare ner. Mer om undantag finns i [kapitlet om exceptions](../exceptions/index.md).

## Testa att det blir ett fel

```java
public static int cookiesPerReindeer(int cookies, int reindeer) {
    if (reindeer < 1) {
        throw new IllegalArgumentException("Det måste finnas minst en ren, men det fanns " + reindeer + ".");
    }

    return cookies / reindeer;
}
```

```java
@Test
void zeroReindeerIsRefused() {
    int cookies = 10;
    int reindeer = 0;

    assertThrows(IllegalArgumentException.class,
        () -> CookieJar.cookiesPerReindeer(cookies, reindeer));
}
```

`assertThrows` är grönt bara om felet är **av den sortens du anger, eller en subklass till den**. Får du `ArithmeticException` ("/ by zero") i stället är testet rött, och det är exakt tipset du behövde: vakten saknas.

Här blandas Act och Assert i samma rad. Det är det enda tillfället där det är rimligt, eftersom anropet måste ske inne i lambdan för att felet ska kunna fångas.

## Fem fällor värda att känna igen

1. **`null` som ingen tänkt på.** `name.length()` kraschar med `NullPointerException`. Vakten löser det.
2. **Heltalsdivision.** `10 / 3` ger `3`, resten försvinner tyst. Resten får du med `%`.
3. **Index utanför.** `bag.get(2)` i en säck med två presenter, eller `bag.get(-1)`. Du får `IndexOutOfBoundsException`, och för en sträng `StringIndexOutOfBoundsException`.
4. **Text som inte är ett tal.** `Integer.parseInt("sju")` kastar `NumberFormatException`. Java har ingen `tryParse`, så du fångar felet själv.
5. **Siffror som är rätt men orimliga.** `-5` år eller `-3` renar. Koden räknar glatt, men verkligheten håller inte med.

Fälla 4 i ett test:

```java
public static OptionalInt tryParseAge(String text) {
    if (text == null) {
        return OptionalInt.empty();
    }

    try {
        int age = Integer.parseInt(text.strip());
        return age < 0 ? OptionalInt.empty() : OptionalInt.of(age);
    } catch (NumberFormatException e) {
        return OptionalInt.empty();
    }
}
```

```java
@ParameterizedTest
@NullAndEmptySource
@ValueSource(strings = {"sju", "-5", "7.5"})
void tryParseAgeNeverCrashes(String text) {
    assertEquals(OptionalInt.empty(), CookieJar.tryParseAge(text));
}

@Test
void tryParseAgeReadsASeven() {
    assertEquals(OptionalInt.of(7), CookieJar.tryParseAge("7"));
}
```

## Ett exempel från början till slut

Så ser det ut när du jagar fällor i en liten metod:

```java
public static String firstLetterOfWish(String wish) {
    return String.valueOf(wish.charAt(0)).toUpperCase();
}
```

1. **Vad kan gå fel?** `null` ger `NullPointerException`. `""` ger `StringIndexOutOfBoundsException`.
2. **Rött test:** skicka in `null` och `""` och förvänta dig `""`. Det blir rött.
3. **Patch:**

   ```java
   public static String firstLetterOfWish(String wish) {
       if (wish == null || wish.isBlank()) {
           return "";
       }

       return String.valueOf(Character.toUpperCase(wish.strip().charAt(0)));
   }
   ```

4. **Grönt.** Kör alla tester, så att du ser att inget annat gick sönder.

```java
@ParameterizedTest
@CsvSource(value = {"NIL, ''", "'', ''", "'  cykel', C"}, nullValues = "NIL")
void firstLetterOfWishSurvivesBadInput(String wish, String expected) {
    assertEquals(expected, ChildNames.firstLetterOfWish(wish));
}
```

I `@CsvSource` blir `''` en tom sträng, och texten du anger i `nullValues` (här `NIL`) blir `null`.

## Prova själv

1. 🟢 Skriv en metod `isAdult(int age)` och ett `@ParameterizedTest` som testar `-1`, `0`, `17` och `18`.
2. 🟡 Skriv en metod som tar en lista presenter och returnerar den första. Vad ska hända med en tom lista? Bestäm, och skriv testet som visar beslutet.

## Vidare

- [Enhetstester från grunden](unit-tests.md): grunden för varje test på den här sidan.
- [TDD i praktiken](tdd-in-practice.md): hur du gör gränsvärden till en del av rytmen.
