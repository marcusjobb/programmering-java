---
title: Fler exempel
author: Marcus Ackre Medina
parent: Testa din kod
nav_order: 18
---
# Fler exempel

I den här övningen fokuserar vi på att skapa testfall för en enkel Java-klass, som hanterar
information om en person. Vi kommer att utforska konstruktorer, `null` och datum. Låt oss
börja med att skapa klassen `Person.java`.

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() { return name; }
    public int getAge() { return age; }
}
```

Självklart måste du förse din Maven med JUnit för att kunna köra testerna. Detta gör du genom att
lägga till följande kod i din `pom.xml`:

```xml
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
```

Detta är en enkel kod som inte gör mycket, men vi kommer att testa den för att se att den fungerar korrekt.

## TL;DR

Denna övning handlar om att testa en Java-klass som hanterar information om en person. Vi kommer
att utforska konstruktorer, `null` och datum. Datum är lömskt: ett test som läser klockan ger olika
svar olika dagar, så vi skickar in klockan (`Clock`) i stället. Med TDD-metoden (Test-Driven
Development) bygger vi upp tester för att säkerställa att vår kod fungerar korrekt.

## När du läst detta ska du kunna

- Förstå vikten av enhetstestning och TDD.
- Skapa grundläggande testfall för en Java-klass.
- Förklara varför ett test som läser dagens datum går sönder med tiden.
- Styra tiden i ett test med `Clock` och testa gränsvärden med `@ParameterizedTest`.

## Skapa testfall för konstruktorn

Låt oss börja med att skapa några testfall för konstruktorn i vår Person-klass. Vi vill se till att
värdena sätts rätt och att konstruktorn fungerar korrekt. Vi börjar med ett enkelt testfall för
att verifiera att namn och ålder sätts korrekt när vi skapar en person.

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class PersonTest {

    @Test
    void constructorSetsNameAndAge() {
        Person person = new Person("Pelle", 25);
        assertEquals("Pelle", person.getName());
        assertEquals(25, person.getAge());
    }
}
```

Nu har vi ett grundläggande testfall som kontrollerar att värdena sätts korrekt när vi skapar en person. Låt oss fortsätta med att testa om konstruktorn kan hantera ett null-värde som namn.

```java
@Test
void constructorAllowsNullName() {
    Person person = new Person(null, 32);
    assertNull(person.getName());
    assertEquals(32, person.getAge());
}
```

Det fungerar alldeles utmärkt! Nu har vi verifierat att det går att skapa en person utan att det kraschar, och vi vet nu med säkerhet att en sträng (namn) kan vara null.

## Utforska datumberäkningar

Nu när vi har testat konstruktorn, ska vi titta på datum. Vi kommer att räkna ut åldern på personen genom att ändra vår konstruktor så att den tar emot ett födelsedatum (`LocalDate`) i stället för en ålder som en `int`.

Första försöket läser klockan direkt: `LocalDate.now()`. Det ser oskyldigt ut, men då beror varje test på *när* det körs. Ett test som väntar sig `16` blir grönt 2026 och rött 2027. Det är ett dolt beroende: klockan. Lösningen är att skicka in klockan. Java har `java.time.Clock` för just det. I produktion använder vi systemklockan, i testet en klocka som alltid visar samma tid.

```java
import java.time.Clock;
import java.time.LocalDate;
import java.time.Period;

public class Person {
    private final String name;
    private final LocalDate birthDate;
    private final Clock clock;

    // I produktion: systemklockan
    public Person(String name, LocalDate birthDate) {
        this(name, birthDate, Clock.systemDefaultZone());
    }

    // I testet: en klocka vi bestämmer själva
    public Person(String name, LocalDate birthDate, Clock clock) {
        this.name = name;
        this.birthDate = birthDate;
        this.clock = clock;
    }

    public String getName() { return name; }
    public LocalDate getBirthDate() { return birthDate; }

    public int getAge() {
        // Period räknar hela år, och tar hänsyn till om födelsedagen har varit i år
        return Period.between(birthDate, LocalDate.now(clock)).getYears();
    }
}
```

Det är värt att stanna vid `Period.between`. Den räknar hela år, så någon som fyller år i december har inte fyllt år i januari. Den naiva formeln `år nu - födelseår` blir fel för precis de fallen.

## Skapa egenskaper och tester för olika åldersbegränsningar

Nu när vi kan beräkna åldern på personen, låt oss skapa metoder för olika åldersbegränsningar. Vi använder `boolean`-värden för att indikera om personen uppfyller åldersbegränsningen eller inte.

```java
// Lägg till i Person
public boolean canGetMarried() {
    // Vi returnerar svaret på jämförelsen, så slipper vi skapa en extra variabel och if-sats
    return getAge() >= 18;
}

public boolean canRetireByAge() {
    return getAge() >= 62;
}
```

Vi har skapat två metoder som kontrollerar om personen kan gifta sig och gå i pension baserat på åldern. Låt oss nu skriva tester för dem. Konstruktortesterna ovan får klockan som sista argument. Idag är 2026-12-17, i alla tester, alltid:

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.time.Clock;
import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneOffset;

import static org.junit.jupiter.api.Assertions.*;

public class PersonTest {

    // En klocka som alltid visar samma tid: gör datumtester helt deterministiska.
    private static final Clock TODAY =
            Clock.fixed(Instant.parse("2026-12-17T12:00:00Z"), ZoneOffset.UTC);

    @Test
    void constructorSetsNameAndBirthDate() {
        Person person = new Person("Pelle", LocalDate.of(2001, 5, 20), TODAY);

        assertEquals("Pelle", person.getName());
        assertEquals(LocalDate.of(2001, 5, 20), person.getBirthDate());
    }

    @Test
    void constructorAllowsNullName() {
        Person person = new Person(null, LocalDate.of(1994, 1, 1), TODAY);

        assertNull(person.getName());
    }

    @ParameterizedTest
    @CsvSource({
            "2026-12-17, 0",   // född idag
            "2010-12-17, 16",  // fyller år idag: redan 16
            "2010-12-18, 15",  // fyller år imorgon: fortfarande 15
            "2000-02-29, 26"   // skottdagsbarn
    })
    void ageCountsFullYears(LocalDate birthDate, int expected) {
        Person person = new Person("Test", birthDate, TODAY);

        assertEquals(expected, person.getAge());
    }

    @ParameterizedTest
    @CsvSource({
            "2008-12-18, false", // 17 år och 364 dagar
            "2008-12-17, true"   // exakt 18 idag
    })
    void canGetMarriedBoundaryAt18(LocalDate birthDate, boolean expected) {
        Person person = new Person("Pelle", birthDate, TODAY);

        assertEquals(expected, person.canGetMarried());
    }

    @ParameterizedTest
    @CsvSource({
            "1964-12-18, false", // 61 år
            "1964-12-17, true"   // 62 idag
    })
    void canRetireByAgeBoundaryAt62(LocalDate birthDate, boolean expected) {
        Person person = new Person("Johan", birthDate, TODAY);

        assertEquals(expected, person.canRetireByAge());
    }
}
```

`@CsvSource` omvandlar texten `2010-12-17` till ett `LocalDate` åt oss. Varje rad blir ett eget testfall: de två konstruktortesterna, fyra åldersfall och fyra gränsfall blir tio testfall. Maven rapporterar:

```text
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
```

Varför två fall per gräns? Fel hamnar nästan alltid *vid* gränsen. Ett test på 17 år och 364 dagar och ett på exakt 18 fångar `>` mot `>=`.

Nu undrar du varför vi inte bara hårdkodar `LocalDate.of(2010, 5, 20)` och förväntar oss `16`. Det är för att svaret då beror på vilken dag testet körs. Med en fast klocka är svaret detsamma varje dag, år efter år. Du skulle också kunna räkna fram födelsedatumet från `LocalDate.now()` i testet, men då testar du med samma dolda beroende som du försöker bli av med, och gränsfallen (imorgon, skottdagen) blir svåra att pricka.

Ibland måste vi skapa smartare tester, för att dynamisk föränderlig information inte ska sabba det
för oss. Datum och tid är svåra att testa mot, därför måste vi se till att grundmaterialet för
testerna är lika anpassningsbart som det vi testar.

Blev ett test rött? Bra! Då gjorde det sitt jobb. Läs vad det säger innan du ändrar något.

## Summan av kardemumman

Grattis! Du har nu utforskat TDD-övningar i Java, där du har testat en enkel Java-klass för att
hantera information om en person. Du har också utforskat konstruktorer, `null` och datum med
`Clock` i Java-programmering. Fortsätt att öva på TDD och enhetstestning, och låt din programmeringsresa bli
ännu roligare och mer inspirerande! Happy coding! 🚀😊
