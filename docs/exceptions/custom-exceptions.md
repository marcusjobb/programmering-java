---
title: Egna exceptions
author: Marcus Ackre Medina
description: "Egna exception-klasser gör fel till typer som anroparen kan fånga. Dessutom: throw vidare och orsakskedjor."
parent: Undantagshantering
nav_order: 20
---

# Egna exceptions

## När du läst detta ska du kunna

- Skapa en egen exception-klass för domänspecifika fel
- Välja mellan checked och unchecked för ditt eget undantag
- Kasta vidare ett undantag utan att tappa information
- Koppla ihop undantag med en orsak (`cause`)

## Varför skapa egna exceptions?

Att kasta en generisk `Exception` fungerar, men berättar ingenting om *vad* som gick fel förutom texten i meddelandet. Anroparen kan inte skilja på "kunden hittades inte" och "kundens saldo räcker inte" utan att läsa strängen.

Egna exception-klasser gör felet till en typ. Anroparen kan fånga exakt det den bryr sig om.

```java
class InsufficientFundsException extends Exception {
    private final BigDecimal balance;
    private final BigDecimal requested;

    InsufficientFundsException(BigDecimal balance, BigDecimal requested) {
        super("Saldo " + balance + " räcker inte för uttag på " + requested + ".");
        this.balance = balance;
        this.requested = requested;
    }

    BigDecimal balance() { return balance; }
    BigDecimal requested() { return requested; }
}
```

```java
class Account {
    private BigDecimal balance = new BigDecimal("300");

    void withdraw(BigDecimal amount) throws InsufficientFundsException {
        if (amount.compareTo(balance) > 0)
            throw new InsufficientFundsException(balance, amount);

        balance = balance.subtract(amount);
    }
}
```

Anroparen kan nu fånga exakt det felet och läsa ut saldo och belopp, till exempel för att visa ett bra felmeddelande i gränssnittet:

```java
try {
    account.withdraw(new BigDecimal("500"));
} catch (InsufficientFundsException e) {
    System.out.println("Du försökte ta ut " + e.requested() + " men har bara " + e.balance() + ".");
}
```

```text
Du försökte ta ut 500 men har bara 300.
```

Konventionen är att namnet slutar på `Exception` och att klassen ärver från `Exception` (eller en mer specifik basklass om det finns en som passar bättre). En exception kan inte vara en `record`, eftersom den måste ärva från `Throwable`.

## Checked eller unchecked?

Förstå valet:

- **`extends Exception`** (checked): den som anropar *måste* fånga eller deklarera. Bra när felet är något anroparen rimligen kan göra något åt, som här (visa saldo, försök med lägre belopp).
- **`extends RuntimeException`** (unchecked): ingen tvingas hantera det. Bra för fel som beror på ett programmeringsfel eller som ändå bara ska bubbla upp till något som loggar det.

```java
class ValidationException extends RuntimeException {
    ValidationException(String message) { super(message); }
    ValidationException(String message, Throwable cause) { super(message, cause); }
}
```

Standardmönstret är att erbjuda minst en konstruktor med bara `message`, och en med `message` och `cause`. Moderna ramverk som Spring föredrar unchecked undantag, så börjar du osäker: välj `RuntimeException`.

## Kasta vidare: throw

Fångar du ett undantag, gör lite och vill kasta det vidare, skriver du `throw e;`:

```java
try {
    try {
        Integer.parseInt("x");
    } catch (NumberFormatException e) {
        System.out.println("loggar");
        throw e;   // samma objekt kastas vidare
    }
} catch (NumberFormatException e) {
    System.out.println(e.getStackTrace()[0].getMethodName());
}
```

```text
loggar
forInputString
```

Utskriften i sista raden visar att stack tracen fortfarande börjar i `Integer.parseInt`, där felet *uppstod*. I Java är `throw e;` alltså ofarligt. Det är en skillnad mot C#, där `throw ex;` nollställer stack tracen och man måste skriva `throw;`. Anledningen är att Java sparar stack tracen när undantagsobjektet *skapas* (med `new`), inte när det kastas.

## Orsakskedjor: cause

Vill du kasta ett *nytt* undantag men behålla informationen om det ursprungliga, skicka med det som `cause`:

```java
static void save(String name) {
    try {
        Integer.parseInt(name);
    } catch (NumberFormatException e) {
        throw new ValidationException("Kunde inte spara kund.", e);
        //                                                      ↑
        //                                   ursprungsundantaget bevaras här
    }
}

try {
    save("x");
} catch (ValidationException e) {
    System.out.println(e.getMessage() + " Orsak: " + e.getCause().getClass().getSimpleName()
            + ": " + e.getCause().getMessage());
}
```

```text
Kunde inte spara kund. Orsak: NumberFormatException: For input string: "x"
```

I en utskriven stack trace dyker orsaken upp under rubriken `Caused by:`, så hela kedjan syns. Det är samma sak som `InnerException` i C#.

## Bra namn

`PlånbokenÄrTomException` säger mer än `Exception` klockan tre på natten. (Svenska tecken i klassnamn går bra i Java, men skriv identifierare på engelska: `WalletEmptyException`.)

Och så en klassiker som dyker upp i min kod då och då:

```java
Exception up = new Exception();
throw up;
```

Ursäkta. Det var något jag kastade.

## TL;DR

Egna exception-klasser gör fel till typer anroparen kan fånga specifikt och läsa strukturerad data från. `extends Exception` för fel anroparen måste hantera, `extends RuntimeException` för resten. Skicka med den ursprungliga orsaken som `cause` när du kastar ett nytt undantag. I Java är `throw e;` ofarligt, stack tracen bevaras.
