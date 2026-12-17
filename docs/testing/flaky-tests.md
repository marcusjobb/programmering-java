---
title: Flaky tests
description: "Ett test som ibland är rött och ibland grönt utan att koden ändrats. Varför det händer och hur du skickar in tiden, slumpen och tillståndet utifrån."
parent: Testa din kod
nav_order: 150
---

# Flaky tests

Ett **flaky test** ("skakigt" test) går ibland grönt och ibland rött **utan att koden ändrats**. Det är det värsta ett testprojekt kan ha, för det förstör förtroendet. När ett rött test är "säkert bara den där som blinkar" slutar alla titta på det, och en dag är det en riktig bugg.

## När du läst detta ska du kunna

- räkna upp de vanligaste orsakerna till flaky tests
- ersätta `LocalDate.now()` med en klocka som skickas in, och testa mot en fast tid
- förklara varför en föränderlig Singleton gör tester flaky

## TL;DR

- Orsakerna är nästan alltid **tid, slump, ordning (delat tillstånd) eller nätverk**.
- Lösningen är nästan alltid att **skicka in** det som varierar (Dependency Injection).
- Ta aldrig bort ett flaky test och kör om tills det blir grönt. Ta reda på vad som skiljer körningarna åt.

---

## Orsak 1: tiden

Nedräkningen till julafton:

```java
public class BadCountdown {

    public int daysToChristmasEve() {
        LocalDate today = LocalDate.now();
        LocalDate eve = LocalDate.of(today.getYear(), 12, 24);
        return (int) ChronoUnit.DAYS.between(today, eve);
    }
}
```

Hur skriver du ett test för den? `assertEquals(3, ...)` är grönt den 21 december och rött alla andra dagar. Klassen frågar själv vad klockan är, och då styr du inte svaret.

Lösningen: klassen ska inte fråga klockan, den ska **få** en klocka. I Java finns klassen `java.time.Clock` för det, och `LocalDate.now(clock)` använder den:

```java
public class Countdown {

    private final Clock clock;

    public Countdown(Clock clock) {
        this.clock = clock;
    }

    public int daysToChristmasEve() {
        LocalDate today = LocalDate.now(clock);
        LocalDate eve = LocalDate.of(today.getYear(), 12, 24);
        return (int) ChronoUnit.DAYS.between(today, eve);
    }
}
```

I programmet skickar du in den riktiga klockan, `Clock.systemDefaultZone()`. I testet skickar du in en **fast klocka** som alltid visar den tid du bestämt. Här slipper du skriva en egen hjälpklass (vilket du får göra i C#): `Clock.fixed` finns redan.

```java
class CountdownTest {

    private static Clock fixedAt(String isoInstant) {
        return Clock.fixed(Instant.parse(isoInstant), ZoneOffset.UTC);
    }

    @Test
    void daysToChristmasEve_onThe21st_returns3() {
        var countdown = new Countdown(fixedAt("2026-12-21T10:00:00Z"));

        assertEquals(3, countdown.daysToChristmasEve());
    }

    @Test
    void daysToChristmasEve_onThe25th_returnsMinus1() {
        var countdown = new Countdown(fixedAt("2026-12-25T10:00:00Z"));

        assertEquals(-1, countdown.daysToChristmasEve());
    }
}
```

Testerna är gröna på den 21 december, den 22 december och på midsommarafton. Klockan står stilla, precis som du bestämt.

## Orsak 2: slumpen

Samma trick fungerar för slump. Anropa inte `Random` inne i klassen. Skicka in *hur man väljer*, till exempel en `IntUnaryOperator` från `java.util.function` (tar antalet alternativ, returnerar ett index), så kan testet bestämma "välj alltid nummer 1":

```java
public class Greeter {

    private static final List<String> GREETINGS = List.of("Ho ho ho!", "God jul!", "Hej hopp!");

    private final IntUnaryOperator pick;   // får (antal) och returnerar ett index

    public Greeter(IntUnaryOperator pick) {
        this.pick = pick;
    }

    public String greet() {
        return GREETINGS.get(pick.applyAsInt(GREETINGS.size()));
    }
}
```

```java
@Test
void greet_pickAlwaysIndex1_returnsGodJul() {
    var greeter = new Greeter(count -> 1);   // testet bestämmer "välj alltid nummer 1"

    assertEquals("God jul!", greeter.greet());
}
```

I programmet skickar du in `new Greeter(new Random()::nextInt)`.

## Orsak 3: delat tillstånd

Du vill att alla ska dela samma inställningar, så du gör en Singleton: en enda instans, globalt åtkomlig, enkelt.

```java
public final class GlobalSettings {

    private static final GlobalSettings INSTANCE = new GlobalSettings();

    private GlobalSettings() {
    }

    public static GlobalSettings getInstance() {
        return INSTANCE;
    }

    private volatile BigDecimal freeShippingFrom = new BigDecimal("500");

    public BigDecimal getFreeShippingFrom() {
        return freeShippingFrom;
    }

    public void setFreeShippingFrom(BigDecimal value) {
        this.freeShippingFrom = value;
    }
}
```

Fällan står i settern. Instansen är en, men värdet kan ändras av vem som helst. Reglen som använder den ser oskyldig ut:

```java
public final class FreeShippingRule {

    public boolean isFree(BigDecimal subtotal) {
        return subtotal.compareTo(GlobalSettings.getInstance().getFreeShippingFrom()) >= 0;
    }
}
```

Titta på klassen: ingen konstruktor, så inget avslöjar att den behöver inställningar. Beroendet är **dolt**. Nu kör två "tester" samtidigt i varsin tråd, ett som sänker gränsen till 100 kr och ett som kontrollerar att en order på 300 kr *inte* får fri frakt:

```java
final int rounds = 300;
AtomicInteger wrongAnswers = new AtomicInteger();

for (int i = 0; i < rounds; i++) {
    Thread testA = new Thread(() -> {   // Test A: sänker gränsen till 100 kr
        GlobalSettings.getInstance().setFreeShippingFrom(new BigDecimal("100"));
        sleep(1);
        GlobalSettings.getInstance().setFreeShippingFrom(new BigDecimal("500"));
    });
    Thread testB = new Thread(() -> {   // Test B: en order på 300 kr ska INTE få fri frakt
        sleep(ThreadLocalRandom.current().nextInt(0, 4));
        if (new FreeShippingRule().isFree(new BigDecimal("300"))) {
            wrongAnswers.incrementAndGet();
        }
    });
    testA.start();
    testB.start();
    testA.join();
    testB.join();
}
System.out.println("Singleton: test B fick fel svar " + wrongAnswers + " av " + rounds + " gånger.");
```

(`sleep` är en liten hjälpmetod som anropar `Thread.sleep`.) Vid tre körningar gav det 83, 75 och 82 fel av 300 (ditt resultat blir ett annat). Siffran ändras mellan körningarna, trots att ingen rört koden. Så ser ett flaky test ut. Vad som händer med JUnit: som standard kör JUnit 5 testerna efter varandra i en tråd, så den här krocken syns först när testerna körs parallellt, eller när ett test glömmer att sätta tillbaka värdet. Singeltonen är lika farlig ändå.

Lösningen är att inställningarna blir ett oföränderligt värde som klassen **får**. En `record` passar bra:

```java
public record ShopSettings(BigDecimal freeShippingFrom) {
}

public final class InjectedFreeShippingRule {

    private final ShopSettings settings;

    public InjectedFreeShippingRule(ShopSettings settings) {
        this.settings = settings;
    }

    public boolean isFree(BigDecimal subtotal) {
        return subtotal.compareTo(settings.freeShippingFrom()) >= 0;
    }
}
```

Konstruktorn berättar ärligt vad klassen behöver, och varje test kan ge den sina egna inställningar:

```java
@Test
void isFree_300kr_withLimit500_isNotFree() {
    var rule = new InjectedFreeShippingRule(new ShopSettings(new BigDecimal("500")));

    assertFalse(rule.isFree(new BigDecimal("300")));
}
```

Varje test har sitt eget objekt, så det finns inget att krocka med. (Vi körde de två testerna för den här varianten med `mvn test`, och de var gröna. Själva trådkörningen ovan gjorde vi bara för singeltonen.)

En liten förvirring: en *bean* som Spring (eller en annan DI-container) hanterar som `singleton` är *inte* samma sak som mönstret ovan. Där är det containern som bestämmer att det bara finns en instans, inte klassen själv med en `static`-instans, och ett test kan bygga sin egen container. Ordet är detsamma, begreppet är ett annat.

Samma sak gäller allt `static` som innehåller data som ändras. Fråga alltid: **vem delar den här?**

## Orsak 4: nätverk och tjänster utifrån

Ett test som ringer en riktig AI-tjänst eller ett riktigt API är grönt när tjänsten är snabb och rött när den inte är det. Byt ut det som lämnar processen mot en låtsasdel (se [SQLite-exemplet](testing-with-sqlite.md) där chatten är en `FakeChatClient`).

## Proffsens tips

När ett test blinkar: ta inte bort det och kör om tills det blir grönt. Fråga i stället *vad skiljer körningen som lyckades från den som misslyckades?* Nästan alltid är svaret tid, slump, ordning eller nätverk, och nästan alltid är lösningen att skicka in det.

Liknelsen: ett flaky test är en våg som visar olika vikt varje gång du ställer dig på den. Du slutar tro på vågen, och då hjälper den inte ens när den har rätt.

## Nästa steg

- Flaky tests är extra giftiga i [CI](tests-in-ci.md), där hela teamet ser den röda bocken.

## Övningar

1. 🟢 Skriv ett test för `Countdown` på julafton själv (24 december). Vad ska svaret vara?
2. 🟢 Leta i ett eget projekt efter `LocalDate.now()`, `LocalDateTime.now()`, `System.currentTimeMillis()` och `new Random()`. Vilka av dem hindrar dig från att skriva ett stabilt test?
3. 🟡 Skriv om en klass som anropar `Random` så att den får in sitt slumpval utifrån, och skriv ett test som alltid väljer samma tal.
