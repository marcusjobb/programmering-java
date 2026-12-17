---
title: Testdubbletter
description: "Dummy, stub, fake, spy och mock: fem sorters låtsasobjekt som ersätter det riktiga i ett test, och skillnaden mellan att kontrollera tillstånd och att kontrollera anrop."
parent: Testa din kod
nav_order: 40
---

# Testdubbletter: dummy, stub, fake, spy och mock

Kassan i en webbshop pratar med fyra saker utanför sig själv: ordrarna, betalningen, klockan och bekräftelsemejlet. I ett test vill vi byta ut dem alla. Vi vill inte debitera riktiga kort eller skicka riktiga mejl varje gång vi kör testerna.

Ersättarna kallas **testdubbletter** (test doubles, som en stuntdubbel i film). De finns i fem sorter, och de skiljer sig i *vad de gör för testet*.

## När du läst detta ska du kunna

- Förklara skillnaden mellan dummy, stub, fake, spy och mock.
- Välja rätt sort för ett givet beroende.
- Förklara varför en fake ofta är bättre än en mock.

## TL;DR

| Sort | Gör | Vi frågar den |
|---|---|---|
| **Dummy** | Finns bara för att koden kräver något. Används aldrig. | Ingenting |
| **Stub** | Ger färdiga svar | Ingenting, den är testets *indata* |
| **Fake** | Riktig men förenklad implementation | Hur ser tillståndet ut? |
| **Spy** | Gör sitt jobb och skriver upp vad som hände | Vad hände? |
| **Mock** | Vet vad som *ska* hända och kontrollerar det | Blev rätt anrop gjort? |

Stub är indata. Mock är utdata. Föredra en fake framför en mock när du kan.

---

## Koden som ska testas

Fyra interface, ett för varje yttre beroende, och en order. I Java skriver vi inte ett `I` framför interfacenamnet, så de heter bara vad de gör. Varje typ ligger i en egen fil i `src/main/java/doubles/`:

```java
public record Order(UUID id, BigDecimal total, LocalDate date) {
}

public interface OrderRepository {
    void add(Order order);

    List<Order> all();
}

public interface PaymentGateway {
    boolean charge(BigDecimal amount);
}

public interface DateProvider {
    LocalDate today();
}

public interface ConfirmationSender {
    void send(Order order);
}

public class PaymentDeclinedException extends RuntimeException {

    public PaymentDeclinedException() {
        super("Betalningen nekades.");
    }
}
```

Beloppet är en `BigDecimal`, för pengar ska aldrig vara `double`. Klockan har fått ett eget litet interface, `DateProvider`. Java har en inbyggd `java.time.Clock` som gör samma jobb, och den dyker upp i [Dolda beroenden: tid och slump](hidden-dependencies.md).

Och klassen vi vill testa. Titta på konstruktorn: alla fyra beroenden kommer utifrån.

```java
public final class CheckoutService {

    private final OrderRepository orders;
    private final PaymentGateway payments;
    private final DateProvider dates;
    private final ConfirmationSender confirmations;

    public CheckoutService(OrderRepository orders, PaymentGateway payments,
                           DateProvider dates, ConfirmationSender confirmations) {
        this.orders = orders;
        this.payments = payments;
        this.dates = dates;
        this.confirmations = confirmations;
    }

    public Order checkout(BigDecimal total) {
        if (total.signum() <= 0) {
            throw new IllegalStateException("Kundvagnen är tom.");
        }
        if (!payments.charge(total)) {
            throw new PaymentDeclinedException();
        }

        var order = new Order(UUID.randomUUID(), total, dates.today());
        orders.add(order);
        confirmations.send(order);
        return order;
    }
}
```

En riktig kassa i produktion och en med låtsasdelar i testet, med samma konstruktor. Det är beroendeinjektion som betalar sig. Är det nytt får du en längre genomgång i [Mocka med Mockito](mocking.md).

## Dummy: skickas med men används aldrig

En dummy finns för att konstruktorn kräver något. Används den ändå ska det smälla:

```java
final class DummyPaymentGateway implements PaymentGateway {

    @Override
    public boolean charge(BigDecimal amount) {
        throw new IllegalStateException("En dummy ska aldrig anropas!");
    }
}
```

Testet: en tom kundvagn ska stoppas innan betalningen rörs.

Alla testerna på sidan ligger i en klass `CheckoutServiceTest` med ett fast datum och en liten hjälpmetod för kronor:

```java
private static final LocalDate TODAY = LocalDate.of(2026, 12, 17);

private static BigDecimal kr(int amount) {
    return BigDecimal.valueOf(amount);
}
```

```java
@Test
void checkoutEmptyCartNeverTouchesThePayment() {
    var service = new CheckoutService(
        new FakeOrderRepository(), new DummyPaymentGateway(), new StubDateProvider(TODAY), new SpyConfirmationSender());

    assertThrows(IllegalStateException.class, () -> service.checkout(kr(0)));
}
```

Skulle kassan anropa betalningen skulle dummyn kasta fel, och testet få fel sorts undantag.

## Stub: färdiga svar

En stub svarar det du bestämt, så att testet kan gå vidare. Vi väljer själva om betalningen lyckas, och vilken dag det är:

```java
final class StubPaymentGateway implements PaymentGateway {

    private final boolean succeeds;

    StubPaymentGateway(boolean succeeds) {
        this.succeeds = succeeds;
    }

    @Override
    public boolean charge(BigDecimal amount) {
        return succeeds;
    }
}

final class StubDateProvider implements DateProvider {

    private final LocalDate today;

    StubDateProvider(LocalDate today) {
        this.today = today;
    }

    @Override
    public LocalDate today() {
        return today;
    }
}
```

```java
@Test
void checkoutDeclinedPaymentThrows() {
    var service = new CheckoutService(
        new FakeOrderRepository(), new StubPaymentGateway(false), new StubDateProvider(TODAY), new SpyConfirmationSender());

    assertThrows(PaymentDeclinedException.class, () -> service.checkout(kr(500)));
}
```

Inga riktiga pengar är inblandade. Stubben är testets *indata*: den ger kassan något att reagera på.

## Fake: enkel men riktig

En fake är en fungerande, förenklad implementation. Här en orderlista i minnet i stället för en databas:

```java
final class FakeOrderRepository implements OrderRepository {

    private final List<Order> orders = new ArrayList<>();

    @Override
    public void add(Order order) {
        orders.add(order);
    }

    @Override
    public List<Order> all() {
        return List.copyOf(orders);
    }
}
```

Med en fake frågar testet efter *tillstånd*: finns ordern?

```java
@Test
void checkoutSavesTheOrderWithTodaysDate() {
    var orders = new FakeOrderRepository();
    var service = new CheckoutService(
        orders, new StubPaymentGateway(true), new StubDateProvider(TODAY), new SpyConfirmationSender());

    var order = service.checkout(kr(1200));

    assertEquals(1, orders.all().size());
    var saved = orders.all().get(0);
    assertEquals(order.id(), saved.id());
    assertEquals(TODAY, saved.date());
}
```

Här används också datumstubben: datumet på ordern blir det vi bestämt i stället för "idag".

## Spy: skriver upp vad som hände

En spy gör sitt jobb (här: skickar ingenting) men skriver upp vad den fick, så att testet kan titta efteråt:

```java
final class SpyConfirmationSender implements ConfirmationSender {

    final List<Order> sent = new ArrayList<>();

    @Override
    public void send(Order order) {
        sent.add(order);
    }
}
```

```java
@Test
void checkoutSendsOneConfirmation() {
    var spy = new SpyConfirmationSender();
    var service = new CheckoutService(
        new FakeOrderRepository(), new StubPaymentGateway(true), new StubDateProvider(TODAY), spy);

    service.checkout(kr(300));

    assertEquals(1, spy.sent.size());
    assertEquals(kr(300), spy.sent.get(0).total());
}
```

## Mock: vi förväntar oss ett anrop

En mock vet vad som *ska* hända och kontrollerar det. En handskriven version:

```java
final class MockPaymentGateway implements PaymentGateway {

    private final List<BigDecimal> charges = new ArrayList<>();

    @Override
    public boolean charge(BigDecimal amount) {
        charges.add(amount);
        return true;
    }

    boolean chargedExactlyOnce(BigDecimal amount) {
        return charges.size() == 1 && charges.get(0).equals(amount);
    }

    boolean neverCharged() {
        return charges.isEmpty();
    }
}
```

```java
@Test
void checkoutChargesExactlyOnceHandWrittenMock() {
    var payments = new MockPaymentGateway();
    var service = new CheckoutService(
        new FakeOrderRepository(), payments, new StubDateProvider(TODAY), new SpyConfirmationSender());

    service.checkout(kr(1200));

    assertTrue(payments.chargedExactlyOnce(kr(1200)));
}
```

I riktiga projekt skriver du sällan en mock för hand. Ett bibliotek gör det åt dig, och [Mocka med Mockito](mocking.md) visar hur. Samma test blir:

```java
@Test
void checkoutChargesExactlyOnceMockito() {
    var payments = mock(PaymentGateway.class);
    when(payments.charge(any())).thenReturn(true);
    var service = new CheckoutService(
        new FakeOrderRepository(), payments, new StubDateProvider(TODAY), new SpyConfirmationSender());

    service.checkout(kr(1200));

    verify(payments).charge(kr(1200));
}
```

`verify(payments)` utan något mer betyder "exakt en gång". Importerna till Mockito-testet är `static org.mockito.Mockito.mock`, `verify` och `when`, samt `static org.mockito.ArgumentMatchers.any`.

## Stub är indata, mock är utdata

Skillnaden mellan stub och mock är *riktningen*. En stub matar testet med värden: "betalningen lyckas", "klockan visar den 17:e". En mock tar emot något från koden och kontrollerar det: "du ringde `charge` exakt en gång".

Orden används slarvigt, även av proffs. I vardagsprat säger folk "att mocka" om alla fem. Det är okej. Idén är densamma: byt ut det riktiga mot något låtsas, så att testet blir snabbt och förutsägbart.

## Föredra en fake framför en mock

Ett test som kontrollerar *tillstånd* ("finns ordern?") överlever en refaktorering. Ett test som kontrollerar *anrop* ("anropades `add` exakt en gång?") går sönder så fort du ändrar hur koden är byggd, trots att den gör rätt sak. Använd en mock när anropet *är* poängen, som att betalningen aldrig får ske två gånger. I övrigt: fake.

## Prova själv

1. 🟢 Vilken sorts dubblett är `StubDateProvider`, och varför går det inte att kalla den en mock?
2. 🟡 Skriv ett test som bevisar att en tom kundvagn aldrig skickar någon bekräftelse, med `SpyConfirmationSender`.
3. 🔴 Byt `FakeOrderRepository` mot en Mockito-mock av `OrderRepository` i ett test. Vad måste du ändra i testet om kassan senare anropar `add` två gånger?

## Vidare

- [Mocka med Mockito](mocking.md): bygg dubbletter utan att skriva klasserna.
- [Dolda beroenden: tid och slump](hidden-dependencies.md): klockan som ett beroende.
