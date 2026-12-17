---
title: "ISP och DIP — vem beror på vem?"
description: "Interface Segregation: dela interfacet efter vem som använder det. Dependency Inversion: låt både logiken och detaljerna bero på en abstraktion."
parent: SOLID
nav_order: 30
---

# ISP och DIP — vem beror på vem?

## När du läst detta ska du kunna

- Dela ett stort interface efter vem som använder det
- Förklara vem som *äger* ett interface i en inverterad design
- Skriva ett test av en tjänst utan konsol, fil eller delad lista
- Avgöra vilka klasser som inte behöver något interface

## ISP: ingen ska tvingas bero på det den inte använder

Fjällstugan ska få en incheckningskiosk i entrén. Kiosken behöver visa ett pris och skapa en bokning. Det enda interface som finns i systemet ser ut så här:

**`BookingSystem.java`**

```java
import java.time.YearMonth;
import java.util.List;

public interface BookingSystem {
    int calculatePrice(BookingRequest request);
    Booking book(String guestName, BookingRequest request);
    void cancel(Booking booking);
    void printReceipt(Booking booking);
    void exportToAccounting(YearMonth month);
    void sendReminderEmail(Booking booking);
    List<Booking> getAllBookings();
}
```

Kiosken använder två av sju metoder. Ändå beror den på alla sju. Det märks på tre sätt:

- **Testa kiosken:** din fake måste implementera `exportToAccounting` och `sendReminderEmail`, med `throw new UnsupportedOperationException()` i varje metod du inte bryr dig om.
- **Ändra bokföringsexporten:** kiosken byggs om, trots att den aldrig rör bokföring.
- **Säkerhet:** kiosken i entrén har nu i princip tillgång till `getAllBookings`. Alla gästers bokningar.

Den sista punkten brukar väcka folk. ISP handlar inte bara om bekväma tester.

Interface Segregation Principle säger: **dela interfacet efter vem som använder det.**

**`PriceQuote.java`**

```java
public interface PriceQuote {
    int calculatePrice(BookingRequest request);
}
```

**`BookingCreator.java`**

```java
public interface BookingCreator {
    Booking book(String guestName, BookingRequest request);
}
```

Kiosken får bara de två. Bokföringen får sitt eget interface. En och samma klass kan implementera alla (en Java-klass får implementera hur många interfaces som helst), men ingen användare ser mer än den behöver.

Märker du släktskapet med [SRP](srp.md)? SRP delar *implementationen* efter vem som ändrar den. ISP delar *gränssnittet* efter vem som använder det.

## DIP: bero på abstraktioner

Typerna som bokningen består av är små, och ligger var för sig:

**`RoomType.java`**

```java
public enum RoomType { STANDARD, FAMILY }
```

**`BookingRequest.java`**

```java
public record BookingRequest(RoomType roomType, int nights) { }
```

**`Booking.java`**

```java
public record Booking(String guestName, BookingRequest request, int price) { }
```

Så här gjorde första versionen av bokningstjänsten. Den räknade, la till i en statisk lista och skrev till konsolen, allt själv:

**`BadBookingService.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class BadBookingService {
    private final PriceCalculator priceCalculator = new PriceCalculator();
    private static final List<String> BOOKINGS = new ArrayList<>();

    public void book(String guestName, BookingRequest request) {
        int price = priceCalculator.calculate(request);
        BOOKINGS.add(guestName + ": " + price);
        System.out.println("Bokat: " + guestName + " " + price + " kr");
    }
}
```

Det betyder att affärslogiken (bokningen) beror på detaljer (en lista i minnet, en konsol). Vill du byta lagring till en databas måste du ändra bokningslogiken. Vill du testa bokningslogiken får du konsolutskrifter och en lista som växer mellan testerna.

Dependency Inversion Principle säger:

1. Högnivåmoduler ska inte bero på lågnivåmoduler. Båda ska bero på abstraktioner.
2. Abstraktionerna ska inte bero på detaljer. Detaljerna ska bero på abstraktionerna.

"Inversion" syftar på att pilen vänder. Förut pekade bokningen på listan. Nu pekar både bokningen och listan på ett interface, och interfacet **ägs av bokningen**: det beskriver vad bokningen behöver, inte vad listan råkar kunna.

Två abstraktioner, en för varje detalj tjänsten inte ska veta något om:

**`BookingRepository.java`**

```java
import java.util.List;

public interface BookingRepository {
    void save(Booking booking);
    List<Booking> getAll();
}
```

**`ReceiptPrinter.java`**

```java
public interface ReceiptPrinter {
    void print(Booking booking);
}
```

Och bokningstjänsten, som nu får det den behöver utifrån:

**`BookingService.java`**

```java
public class BookingService implements BookingCreator {
    private final PriceCalculator priceCalculator;
    private final BookingRepository repository;
    private final ReceiptPrinter receiptPrinter;

    public BookingService(PriceCalculator priceCalculator, BookingRepository repository, ReceiptPrinter receiptPrinter) {
        this.priceCalculator = priceCalculator;
        this.repository = repository;
        this.receiptPrinter = receiptPrinter;
    }

    @Override
    public Booking book(String guestName, BookingRequest request) {
        var booking = new Booking(guestName, request, priceCalculator.calculate(request));
        repository.save(booking);
        receiptPrinter.print(booking);
        return booking;
    }
}
```

`BookingService` vet inte om bokningarna hamnar i en lista, en databas eller en fil. Den vet inte om kvittot skrivs till konsolen, en skrivare eller ett mejl. Den implementerar dessutom bara `BookingCreator`, så kiosken ser inte mer än `book`.

Detaljerna, var och en i sin fil:

**`InMemoryBookingRepository.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class InMemoryBookingRepository implements BookingRepository {
    private final List<Booking> bookings = new ArrayList<>();

    @Override
    public void save(Booking booking) {
        bookings.add(booking);
    }

    @Override
    public List<Booking> getAll() {
        return List.copyOf(bookings);
    }
}
```

**`ConsoleReceiptPrinter.java`**

```java
public class ConsoleReceiptPrinter implements ReceiptPrinter {
    @Override
    public void print(Booking booking) {
        System.out.println("Bokat: " + booking.guestName() + " " + booking.price() + " kr");
    }
}
```

`PriceCalculator` är en vanlig klass som räknar pris per natt och rumstyp (895 kr per natt för standard, 1 295 kr för familjerum, siffror jag hittat på för exemplet):

**`PriceCalculator.java`**

```java
public class PriceCalculator {
    public int calculate(BookingRequest request) {
        int perNight = switch (request.roomType()) {
            case STANDARD -> 895;
            case FAMILY -> 1295;
        };
        return perNight * request.nights();
    }
}
```

Den har inte fått något interface, och det finns en anledning (se nedan).

Skillnaden mot [Dependency Inversion vs Dependency Injection](../repository-dependency-inversion.md#dependency-inversion-vs-dependency-injection--inte-samma-sak) är att DIP är principen du följer här. Att *någon* skapar `InMemoryBookingRepository` och skickar in den är injektionen, och den tas upp i [Composition root](../composition-root.md).

Kör vi båda versionerna ser det likadant ut utifrån:

```text
Bokat: Kalle 1790 kr
Bokat: Pelle 1295 kr
```

Det är poängen: beteendet är detsamma, men beroendena pekar åt ett annat håll.

## Testet som tidigare inte gick att skriva

Nu kan bokningslogiken testas utan konsol och utan delad lista. En tyst kvittoskrivare i testmappen räcker:

**`SilentReceiptPrinter.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class SilentReceiptPrinter implements ReceiptPrinter {
    public final List<Booking> printed = new ArrayList<>();

    @Override
    public void print(Booking booking) {
        printed.add(booking);
    }
}
```

```java
@Test
void book_savesBookingAndPrintsReceipt_withoutConsoleOrSharedList() {
    var repository = new InMemoryBookingRepository();
    var printer = new SilentReceiptPrinter();
    var service = new BookingService(new PriceCalculator(), repository, printer);

    var booking = service.book("Kalle", new BookingRequest(RoomType.STANDARD, 2));

    assertEquals(1790, booking.price());
    assertEquals(1, repository.getAll().size());
    assertEquals(1, printer.printed.size());
}
```

Varje test får sin egen lista, så testerna fungerar oavsett i vilken ordning de körs.

## DIP kan också överdrivas

Ett interface per klass, "ifall vi byter implementation", är en av de vanligaste formerna av överdesign i Java-projekt. Finns det bara en implementation, och inget skäl att testa utan den, kostar interfacet mer än det ger: en fil till, ett hopp till i "Go to implementation" och en abstraktion som bara speglar klassen.

Lägg märke till att `PriceCalculator` *inte* har fått något interface. Den har inga sidoeffekter, den pratar inte med disk eller nätverk, och den går att testa som den är. Gränsen drogs där det finns något att skydda sig mot: lagring och utskrift.

> Abstrahera bort det som är långsamt, osäkert eller kan bytas ut. Inte allt.

## Prova själv

Rita beroendena i `BadBookingService` och i `BookingService` som pilar. Åt vilket håll pekar pilen mellan bokningslogiken och listan i varje version?

<details>
<summary>Lösningsförslag</summary>

I första versionen pekar pilen från bokningslogiken till listan och konsolen. I den nya pekar både `BookingService` och `InMemoryBookingRepository` på `BookingRepository`. Pilen från detaljen (listan) går nu *uppåt*, mot abstraktionen. Det är inversionen.

</details>

## TL;DR

ISP: dela ett interface efter vem som använder det, så att ingen beror på metoder den inte behöver. DIP: låt logiken och detaljerna bero på en abstraktion som *logiken* äger, så att lagring och utskrift går att byta och testa. Abstrahera det som är långsamt, osäkert eller utbytbart, och lämna resten som vanliga klasser.
