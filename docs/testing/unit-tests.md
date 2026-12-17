---
title: Enhetstester från grunden
description: "Ett enhetstest kör en liten bit kod och kontrollerar svaret. Här sätter du upp ett Maven-projekt med JUnit 5, skriver ditt första test och lär dig Arrange–Act–Assert, @Test och @ParameterizedTest."
parent: Testa din kod
nav_order: 20
---

# Enhetstester från grunden

Tomten har skrivit en kalender som räknar dagar till julafton. Den ser rätt ut. Men "ser rätt ut" är ingen garanti, och Tomten vill inte sitta med fingrarna på kalendern varje december och räkna själv. Han vill ha ett **test**: ett litet program som ställer kalendern en fråga och säger till om svaret är fel.

## När du läst detta ska du kunna

- Sätta upp ett Maven-projekt med JUnit 5 bredvid din kod.
- Skriva ett test med `@Test` och kontrollera svaret med `assertEquals`.
- Dela upp testet i Arrange, Act och Assert.
- Köra samma test med flera värden med `@ParameterizedTest`.
- Namnge ett test så att det berättar vad som gick sönder.

## TL;DR

- Ett enhetstest anropar en liten bit kod och kontrollerar resultatet.
- Testerna ligger i `src/test/java`, bredvid din kod i `src/main/java`. Pilen går bara åt ett håll.
- Arrange (förbered), Act (kör), Assert (kontrollera).
- `@Test` är ett test. `@ParameterizedTest` med `@CsvSource` är samma test med flera värden.
- Testnamnet ska vara ett påstående: det är det du läser när testet blir rött.

---

## Koden som ska testas

Kalendern är en enda metod:

```java
package calendar;

import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

public final class ChristmasCalendar {

    private ChristmasCalendar() {
    }

    public static long daysUntilChristmasEve(LocalDate today) {
        LocalDate christmasEve = LocalDate.of(today.getYear(), 12, 24);
        return ChronoUnit.DAYS.between(today, christmasEve);
    }
}
```

`LocalDate` är ett datum utan klockslag. `ChronoUnit.DAYS.between(a, b)` räknar antalet dagar från `a` till `b`, och blir negativt om `b` ligger före `a`.

## Ett testprojekt bredvid koden

I Maven bor koden och testerna i **samma projekt**, men i två olika mappar:

```text
kalender/
├── pom.xml
└── src/
    ├── main/java/calendar/ChristmasCalendar.java
    └── test/java/calendar/ChristmasCalendarTest.java
```

Testerna får se din kod, men koden ser aldrig testerna. De hamnar inte heller i det färdiga programmet.

```mermaid
flowchart LR
    Tests["src/test/java<br/>(JUnit 5)"] -->|använder| App["src/main/java<br/>(din kod)"]
```

I `pom.xml` behövs JUnit 5 med `test` som scope, och Surefire-pluginet som kör testerna när du skriver `mvn test`:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>kalender</groupId>
    <artifactId>kalender</artifactId>
    <version>1</version>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>
        </plugins>
    </build>
</project>
```

Samma sak går att göra i IntelliJ, Eclipse eller VS Code via "New Project" med Maven. Det som räknas är resultatet: mappen `src/test/java` och JUnit i `pom.xml`. Kör sedan `mvn test` i terminalen, eller tryck på den gröna pilen bredvid testet i din editor.

Mer om att köra tester och TDD-rytmen finns i [TDD](tdd.md).

## Det första testet

```java
package calendar;

import static org.junit.jupiter.api.Assertions.assertEquals;

import java.time.LocalDate;
import org.junit.jupiter.api.Test;

class ChristmasCalendarTest {

    @Test
    void isZeroOnChristmasEve() {
        // Arrange
        LocalDate today = LocalDate.of(2026, 12, 24);

        // Act
        long days = ChristmasCalendar.daysUntilChristmasEve(today);

        // Assert
        assertEquals(0, days);
    }
}
```

Klassen och metoden behöver inte vara `public` i JUnit 5. Det räcker att metoden har `@Test`.

Gissa innan du kör: rött eller grönt? Skriv ner gissningen och kör sedan `mvn test`. Det är en vana värd att skaffa. Den som gissar rätt förstår koden. Den som gissar fel har just lärt sig något.

Lägg märke till testnamnet. Läser du testrapporten högt låter den som en regel: *"Is zero on Christmas Eve."*

## Arrange, Act, Assert

Alla bra tester har samma tre delar, i samma ordning:

| Del | Vad du gör | I exemplet |
|---|---|---|
| **Arrange** | Förbereder det som behövs | `LocalDate today = LocalDate.of(2026, 12, 24);` |
| **Act** | Kör det som testas, en gång | `ChristmasCalendar.daysUntilChristmasEve(today)` |
| **Assert** | Kontrollerar att svaret blev rätt | `assertEquals(0, days);` |

Skriv gärna kommentarerna `// Arrange`, `// Act` och `// Assert` tills tredelningen sitter. Efter ett tag ser du den utan.

I `assertEquals(förväntat, faktiskt)` står det förväntade värdet först. Byter du plats blir felmeddelandet missvisande: det som koden faktiskt svarade presenteras som det du väntade dig. Testa själv genom att skriva `assertEquals(3, 1 + 1)`:

```text
org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
```

## Samma test med många värden: `@ParameterizedTest`

Ett test med en dag räcker inte. Men tre nästan likadana tester som bara skiljer på datumet är tråkigt att skriva och tråkigt att läsa. Då använder du `@ParameterizedTest`:

```java
@ParameterizedTest
@CsvSource({
    "2026-12-23, 1",
    "2026-12-01, 23",
    "2026-01-01, 357"
})
void countsTheDaysLeft(LocalDate today, long expected) {
    long days = ChristmasCalendar.daysUntilChristmasEve(today);

    assertEquals(expected, days);
}
```

Du behöver två extra importer: `org.junit.jupiter.params.ParameterizedTest` och `org.junit.jupiter.params.provider.CsvSource`. Beroendet `junit-jupiter` från `pom.xml` ovan innehåller dem.

Varje rad i `@CsvSource` är ett eget testfall med egen rad i testrapporten. JUnit gör om texten `2026-12-23` till ett `LocalDate` åt dig, så att du slipper skicka in år, månad och dag som tre separata tal.

Och efter julafton? Kalendern räknar inte om till nästa år. Det är värt att skriva ner som ett test, så att beteendet är dokumenterat:

```java
@Test
void isNegativeAfterChristmasEve() {
    long days = ChristmasCalendar.daysUntilChristmasEve(LocalDate.of(2026, 12, 26));

    assertEquals(-2, days);
}
```

Är det rätt att svaret är −2? Det är en fråga för den som äger kalendern. Testet gör att beslutet syns.

## Ett test, ett beteende

Ett test ska svara på **en** fråga. Då vet du direkt vad som är fel när det blir rött. Har testnamnet ordet "And" i sig, eller finns det flera Act, är det troligen två tester som delar på en metod.

## Testnamn

Namnge testet efter beteendet, inte efter metoden. Ett vanligt mönster är `metod_scenario_förväntatResultat`, till exempel `calculate_zeroGrams_throws`. Ett annat är att skriva namnet som en mening, som `isZeroOnChristmasEve`. Välj ett och håll dig till det i projektet. Det viktiga är att någon som bara ser listan med röda tester förstår vad som är trasigt utan att öppna koden.

## När det inte fungerar

| Det här händer | Det betyder oftast |
|---|---|
| Testet körs inte, och `mvn test` säger inget om det | Metoden saknar `@Test`, eller är `private`. JUnit 5 hoppar tyst över båda. Kolla antalet i raden `Tests run:`. |
| `package org.junit.jupiter.api does not exist` | JUnit saknas i `pom.xml`, eller så har beroendet fel `scope`. |
| Testet syns inte i editorns testfönster | Läs in Maven-projektet på nytt (reload) en gång. |

## Prova själv

1. 🟢 Skapa ett Maven-projekt med ett test till ett av dina egna gamla program. Det räcker att `mvn test` går grönt med ett enda test.
2. 🟡 Skriv ett test som du *vet* går rött. Kör det och läs felmeddelandet: vad förväntades, vad blev det?

<details>
<summary>Lösningsförslag</summary>

1. Ett minsta test:

   ```java
   class SmokeTest {

       @Test
       void onePlusOneIsTwo() {
           assertEquals(2, 1 + 1);
       }
   }
   ```

2. Ändra till `assertEquals(3, 1 + 1)`. Felet säger `expected: <3> but was: <2>`. Därför ska det förväntade värdet stå först.

Har du löst det på ett annat sätt är det inte fel. Huvudsaken är att du har sett ett rött test och förstått varför.

</details>

## Vidare

- [Vad kan gå fel?](edge-cases.md): vilka värden du ska testa med, och var buggarna bor.
- [TDD](tdd.md): skriv testet först.
- [Bra tester och testtäckning](test-quality.md): hur du vet att testerna faktiskt kontrollerar något.
