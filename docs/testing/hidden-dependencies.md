---
title: "Dolda beroenden: tid och slump"
description: "Slumptal, klockan och kod som inte är skriven än är beroenden som gör tester olika från körning till körning. Så tar du ifrån koden tärningarna och klockan."
parent: Testa din kod
nav_order: 50
---

# Dolda beroenden: tid och slump

Ett test ska ge **samma svar varje gång**. Men slumpen ger per definition ett nytt svar varje gång, och klockan visar en ny tid varje sekund. Hur testar man något som styrs av tärningar och kalendrar?

Svaret: man tar ifrån koden dess tärningar och klocka, och ger den egna. Samma knep som i [Mockning med Mockito](mocking.md), men nu för beroenden som man lätt glömmer att de *är* beroenden.

## När du läst detta ska du kunna

- Känna igen slump, tid och `UUID.randomUUID()` som beroenden.
- Göra dem styrbara med ett litet interface.
- Testa kod mot ett beroende som ännu inte är skrivet.

## TL;DR

- Allt som är *slumpat, beroende av tiden eller kommer utifrån* ska in genom konstruktorn.
- Ett test som ibland är rött kallas *flaky*, och är det värsta som finns: till slut litar ingen på något test.
- Skriv ner vilka svar du förväntar dig, så upptäcker du vilka metoder interfacet behöver.

---

## Slumpen: spelet "Gissa talet"

Datorn tänker på ett hemligt tal mellan 1 och 100. Du gissar, och datorn säger "för lågt", "för högt" eller "rätt". Den räknar också dina försök.

Så här ser det ut om spelet slår sitt tal själv, med ett riktigt `Random`:

```java
var game = new GuessingGame();
assertEquals(GuessResult.TOO_LOW, game.guess(50));
```

Är det hemliga talet 73 är testet grönt. Är det 12 är det rött. Du kör det lokalt och det går bra. Du kör det på servern och det går dåligt. Det är ett **flaky test**, ett test som ibland ljuger. Efter ett tag slutar alla lita på *alla* testerna.

### Ett kontrakt för "ge mig ett slumptal"

Spelet ska inte *slå* tärningen. Det ska *be om* ett tal:

```java
public interface RandomNumber {

    /** Ett slumptal från min (med) till max (utan). */
    int next(int minInclusive, int maxExclusive);
}
```

```java
public class SystemRandom implements RandomNumber {

    @Override
    public int next(int minInclusive, int maxExclusive) {
        return ThreadLocalRandom.current().nextInt(minInclusive, maxExclusive);
    }
}
```

Kommentaren spelar roll: `nextInt(1, 101)` ger tal från 1 till och med 100. Slutvärdet ingår **inte**, och det är en klassisk fälla. Vi kommer att testa just det.

`SystemRandom` behöver inget eget test. Den har ingen logik, bara en rad som skickar vidare. Ett test av den skulle bara visa att Java fungerar.

### Spelet

```java
public enum GuessResult {
    TOO_LOW, TOO_HIGH, CORRECT
}
```

```java
public class GuessingGame {

    private final int secret;
    private int attempts;

    public GuessingGame(RandomNumber random) {
        secret = random.next(1, 101);
    }

    public int getAttempts() {
        return attempts;
    }

    public GuessResult guess(int number) {
        attempts++;
        if (number < secret) {
            return GuessResult.TOO_LOW;
        }
        if (number > secret) {
            return GuessResult.TOO_HIGH;
        }
        return GuessResult.CORRECT;
    }
}
```

### Testerna

Nu bestämmer **vi** vilket tal slumpen "slår". Hjälpmetoden `gameWithSecret` ger ett spel där det hemliga talet är det vi vill:

```java
private static GuessingGame gameWithSecret(int secret) {
    var random = mock(RandomNumber.class);
    when(random.next(1, 101)).thenReturn(secret);
    return new GuessingGame(random);
}

@ParameterizedTest
@CsvSource({"10, TOO_LOW", "99, TOO_HIGH", "42, CORRECT"})
void guessComparesWithTheSecret(int guess, GuessResult expected) {
    var game = gameWithSecret(42);

    assertEquals(expected, game.guess(guess));
}

@Test
void attemptsCountsEveryGuess() {
    var game = gameWithSecret(42);

    game.guess(1);
    game.guess(2);
    game.guess(42);

    assertEquals(3, game.getAttempts());
}

@Test
void newGameAsksForANumberBetween1And100Once() {
    var random = mock(RandomNumber.class);

    new GuessingGame(random);

    verify(random).next(1, 101);
}
```

Det sista testet är ett riktigt jobb för `verify`: att spelet ber om rätt intervall är en regel vi inte kan se på något annat sätt, eftersom slumpen bara ger oss ett tal.

`when(random.next(1, 101)).thenReturn(secret)` svarar *bara* när intervallet är exakt 1 och 101. Ber spelet om något annat får det `0` tillbaka, och testerna blir röda. Det är en bra bieffekt.

### Bryt spelet med flit

Ändra `random.next(1, 101)` till `random.next(1, 100)` i `GuessingGame`. Spelet ser fortfarande ut att fungera, men det hemliga talet kan aldrig bli 100. Det är exakt den sortens fel som ingen märker förrän en användare klagar. Kör testerna: fyra blir röda. `newGameAsksForANumberBetween1And100Once` ser att spelet bad om fel intervall, och de tre andra (två av gissningsfallen och `twoGamesCanHaveTwoDifferentSecrets`) misslyckas för att mocken inte svarar på något annat intervall än det den fått veta, så det hemliga talet blir `0`. Ångra ändringen.

Två spel med olika hemliga tal går också:

```java
@Test
void twoGamesCanHaveTwoDifferentSecrets() {
    var random = mock(RandomNumber.class);
    when(random.next(1, 101)).thenReturn(7, 63);

    var first = new GuessingGame(random);
    var second = new GuessingGame(random);

    assertEquals(GuessResult.CORRECT, first.guess(7));
    assertEquals(GuessResult.CORRECT, second.guess(63));
}
```

## Tiden: en ålder som ändras varje dag

En `Person` har ett namn, ett födelsedatum och en ålder. Åldern har en finess: **den ändras varje dag**. Den får därför inte sparas som ett tal när personen skapas. Den ska **räknas ut varje gång någon frågar**, med hjälp av dagens datum.

Anropar `Person` själv `LocalDate.now()` får du olika svar beroende på när du kör testet. Ett test som är grönt i dag är rött den 24 december, som är Leias födelsedag. Det är en tidsinställd bomb.

Lösningen är den vanliga: klassen *ber om* dagens datum.

```java
public interface DateProvider {
    LocalDate today();
}
```

```java
public class SystemDateProvider implements DateProvider {

    @Override
    public LocalDate today() {
        return LocalDate.now();
    }
}
```

```java
public class Person {

    private final String name;
    private final LocalDate birthday;
    private final DateProvider dates;

    public Person(String name, LocalDate birthday, DateProvider dates) {
        this.name = name;
        this.birthday = birthday;
        this.dates = dates;
    }

    public String getName() {
        return name;
    }

    public LocalDate getBirthday() {
        return birthday;
    }

    public int getAge() {
        return Period.between(birthday, dates.today()).getYears();
    }
}
```

`getAge` läser så här:

1. Fråga klockan vilken dag det är.
2. `Period.between(birthday, today)` räknar ut hur lång tid som gått, uppdelat i år, månader och dagar.
3. `getYears()` ger de hela åren. Har personen inte fyllt år *än i år* räknas det sista året inte med.

Att räkna ut en ålder för hand, med årtal och en jämförelse, är lätt att göra fel. `Period` gör det åt dig.

Observera att åldern inte lagras i något fält. Det är det som gör att den "ändras varje dag".

### Testerna

Leia är född den 24 december 2000, och vi bestämmer vilken dag klockan visar:

```java
private static final LocalDate BIRTHDAY = LocalDate.of(2000, 12, 24);

@Test
void ageIsStillTheOldOneTheDayBeforeTheBirthday() {
    var dates = mock(DateProvider.class);
    when(dates.today()).thenReturn(LocalDate.of(2026, 12, 23));
    var leia = new Person("Leia", BIRTHDAY, dates);

    assertEquals(25, leia.getAge());
}

@Test
void ageGoesUpByOneOnTheBirthday() {
    var dates = mock(DateProvider.class);
    when(dates.today()).thenReturn(LocalDate.of(2026, 12, 24));
    var leia = new Person("Leia", BIRTHDAY, dates);

    assertEquals(26, leia.getAge());
}

@Test
void ageIsCalculatedAgainWhenTheDayChanges() {
    var dates = mock(DateProvider.class);
    when(dates.today()).thenReturn(LocalDate.of(2026, 12, 23), LocalDate.of(2026, 12, 24));
    var leia = new Person("Leia", BIRTHDAY, dates);

    int before = leia.getAge();
    int after = leia.getAge();

    assertEquals(25, before);
    assertEquals(26, after);
}
```

Det tredje testet är hela poängen. `thenReturn(a, b)` ger olika datum i följd: första gången någon frågar är det den 23:e, andra gången den 24:e. Åldern *räknas om varje gång*. Och dagen före, dagen på och dagen efter är gränsfallen där tidsbuggar bor.

### Skapa buggen

Det vanligaste misstaget är att räkna ut åldern *en gång* i konstruktorn och spara den:

```java
private final int age;

public Person(String name, LocalDate birthday, DateProvider dates) {
    this.name = name;
    this.birthday = birthday;
    this.dates = dates;
    this.age = Period.between(birthday, dates.today()).getYears();
}

public int getAge() {
    return age;
}
```

Då blir `ageIsCalculatedAgainWhenTheDayChanges` rött. Hade vi inte haft det testet hade buggen levt i produktion tills någon firade en födelsedag.

### Den inbyggda varianten: `java.time.Clock`

Java har en inbyggd klass, `java.time.Clock`, som gör samma sak som vårt `DateProvider`. Nästan alla metoder i `java.time` har en variant som tar en `Clock`: `LocalDate.now(clock)`, `Instant.now(clock)` och så vidare. Du skickar in klockan i konstruktorn, precis som förut:

```java
public class PersonWithClock {

    private final String name;
    private final LocalDate birthday;
    private final Clock clock;

    public PersonWithClock(String name, LocalDate birthday, Clock clock) {
        this.name = name;
        this.birthday = birthday;
        this.clock = clock;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return Period.between(birthday, LocalDate.now(clock)).getYears();
    }
}
```

I testet byter du ut klockan mot `Clock.fixed`, en klocka som står still på ett klockslag du väljer:

```java
@Test
void ageFollowsTheFixedClock() {
    var clock = Clock.fixed(Instant.parse("2026-12-23T12:00:00Z"), ZoneOffset.UTC);
    var leia = new PersonWithClock("Leia", BIRTHDAY, clock);

    assertEquals(25, leia.getAge());
}
```

I produktion skickar du `Clock.systemDefaultZone()`.

En sak saknas dock: `Clock.fixed` står *helt* still, och det finns ingen färdig klocka i JDK:n som går att ställa fram. Vill du testa att tiden går skriver du en liten klocka själv, ett tjugotal rader:

```java
final class MutableClock extends Clock {

    private final ZoneId zone;
    private Instant now;

    MutableClock(Instant start, ZoneId zone) {
        this.now = start;
        this.zone = zone;
    }

    void advance(Duration duration) {
        now = now.plus(duration);
    }

    @Override
    public ZoneId getZone() {
        return zone;
    }

    @Override
    public Clock withZone(ZoneId newZone) {
        return new MutableClock(now, newZone);
    }

    @Override
    public Instant instant() {
        return now;
    }
}
```

```java
@Test
void ageFollowsTheMutableClock() {
    var clock = new MutableClock(Instant.parse("2026-12-23T12:00:00Z"), ZoneOffset.UTC);
    var leia = new PersonWithClock("Leia", BIRTHDAY, clock);

    assertEquals(25, leia.getAge());

    clock.advance(Duration.ofDays(1));

    assertEquals(26, leia.getAge());
}
```

På ett riktigt jobb är `Clock` ofta det du ska välja, för den finns redan i språket och alla vet vad den är. Vi byggde `DateProvider` själva här för att du ska *se* hur det fungerar, och principen är exakt densamma.

## En klass som inte är skriven än

Du ska bygga `BookingService`, som bokar biljetter. Den behöver veta vad en biljett kostar. Det jobbet har en kollega fått: en klass som slår upp priser. Men kollegan är sjuk och klassen finns inte än.

Man väntar inte. Man **bestämmer vilka svar man förväntar sig**, och bygger sitt eget system mot dem. Att skriva ner svaren avslöjar dessutom vilka metoder interfacet behöver. Testet bestämmer kontraktet, i stället för att du gissar.

| Frågan `BookingService` vill ställa | Svar vi väntar oss | Vilken metod behövs? |
|---|---|---|
| "Går det att boka till Tatooine?" | `true` | något som svarar ja eller nej: `boolean` |
| "Går det att boka till Alderaan?" | `false` (av förklarliga skäl) | samma metod, annat svar |
| "Vad kostar en biljett till Tatooine?" | `100` | något som svarar med ett belopp: `BigDecimal` |

Tre frågor men bara två sorters svar, så två metoder räcker:

```java
public interface TicketPrices {
    boolean isOpen(String destination);

    BigDecimal getPrice(String destination);
}
```

```java
public class BookingService {

    private final TicketPrices prices;

    public BookingService(TicketPrices prices) {
        this.prices = prices;
    }

    public BigDecimal book(String destination, int passengers) {
        if (!prices.isOpen(destination)) {
            throw new IllegalStateException(destination + " är stängd för bokning.");
        }

        return prices.getPrice(destination).multiply(BigDecimal.valueOf(passengers));
    }
}
```

```java
@Test
void bookMultipliesThePriceWithThePassengers() {
    var prices = mock(TicketPrices.class);
    when(prices.isOpen("Tatooine")).thenReturn(true);
    when(prices.getPrice("Tatooine")).thenReturn(BigDecimal.valueOf(100));
    var service = new BookingService(prices);

    var total = service.book("Tatooine", 3);

    assertEquals(BigDecimal.valueOf(300), total);
}

@Test
void bookThrowsAndNeverAsksForAPriceWhenTheDestinationIsClosed() {
    var prices = mock(TicketPrices.class);
    when(prices.isOpen("Alderaan")).thenReturn(false);
    var service = new BookingService(prices);

    assertThrows(IllegalStateException.class, () -> service.book("Alderaan", 2));
    verify(prices, never()).getPrice(anyString());
}
```

Titta på vad som testas, för det är lärdomen. Det första testet bevisar att `BookingService` räknar `100 × 3 = 300`. Mocken är bara en källa till siffran 100: det är *systemet* (multiplikationen) som bevisas. Det andra bevisar två saker om systemet: det kastar felet, och det frågar inte ens efter ett pris när destinationen är stängd. Det är en regel i `BookingService`, inte i mocken.

Testerna är gröna fast ingen har skrivit kollegans klass. När den är klar uppfyller den `TicketPrices`, och varken `BookingService` eller testerna behöver ändras. Du byter bara vad du skickar in i `new BookingService(...)`. Det kallas ibland *kontrakt först* (contract-first): två team kommer överens om ett litet interface, jobbar var för sig och sätter ihop dem sist. Två metoder är lättare att komma överens om än tjugo.

## Proffstips

Sök efter `LocalDate.now()`, `LocalDateTime.now()`, `Instant.now()`, `new Random()`, `Math.random()` och `UUID.randomUUID()` i en gammal kodbas och du hittar en lista över allt som är svårt att testa. Alla gör ett test olika från körning till körning. Och glöm aldrig gränsfallen: dagen före, dagen på, dagen efter.

## Prova själv

1. 🟢 Skriv ett test som kontrollerar att en person som är född *samma dag som klockan visar* är 0 år.
2. 🟡 Skriv ett test som bevisar att `BookingService` frågar efter priset exakt en gång när du bokar till Tatooine.

<details>
<summary>Lösningsförslag</summary>

1.

```java
@Test
void ageIsZeroOnTheDayOfBirth() {
    var dates = mock(DateProvider.class);
    when(dates.today()).thenReturn(BIRTHDAY);
    var grogu = new Person("Grogu", BIRTHDAY, dates);

    assertEquals(0, grogu.getAge());
}
```

2.

```java
@Test
void bookAsksForThePriceExactlyOnce() {
    var prices = mock(TicketPrices.class);
    when(prices.isOpen("Tatooine")).thenReturn(true);
    when(prices.getPrice("Tatooine")).thenReturn(BigDecimal.valueOf(100));
    var service = new BookingService(prices);

    service.book("Tatooine", 3);

    verify(prices, times(1)).getPrice("Tatooine");
}
```

Varför är det värt att kontrollera? Skriver någon `getPrice` i en loop per passagerare skulle varje anrop kunna kosta ett nätverksanrop. Då blir testet rött.

</details>

## Vidare

- [Testa kod som pratar med internet](testing-http-clients.md): byt ut nätverkslagret.
- [Testdubbletter](test-doubles.md): vilken sorts låtsasobjekt är `DateProvider`-mocken?
