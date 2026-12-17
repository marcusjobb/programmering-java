---
title: Decorator
description: "Du vill lägga till extra funktionalitet på ett objekt, men arv ger en explosion av underklasser för varje kombination. Decorator slår in objektet i lager."
parent: "Strukturmönster (Structural)"
nav_order: 40
---

# Decorator

## Problemet

Du vill lägga till extra funktionalitet på ett objekt, men arv skulle ge dig en explosion av underklasser för varje kombination (`EmailNotifier`, `EmailWithSmsNotifier`, `EmailWithSmsWithPushNotifier`...).

## Lösningen

```java
interface Notifier {
    void send(String message);
}

class EmailNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("E-post: " + message);
    }
}

// Decorator: omsluter en Notifier, lägger till egen logik, skickar vidare
abstract class NotifierDecorator implements Notifier {
    protected final Notifier wrapped;

    protected NotifierDecorator(Notifier wrapped) {
        this.wrapped = wrapped;
    }

    @Override
    public void send(String message) {
        wrapped.send(message);
    }
}

class SmsDecorator extends NotifierDecorator {
    SmsDecorator(Notifier wrapped) {
        super(wrapped);
    }

    @Override
    public void send(String message) {
        super.send(message);                      // Skicka vidare till det inslagna objektet
        System.out.println("SMS: " + message);    // Lägg till egen funktionalitet
    }
}
```

```java
Notifier notifier = new SmsDecorator(new EmailNotifier());
notifier.send("Din beställning har skickats.");
// E-post: Din beställning har skickats.
// SMS: Din beställning har skickats.
```

Vill du lägga till push-notiser också, skriv en `PushDecorator` och slå in ytterligare ett lager. Ingen befintlig kod ändras, och kombinationerna byggs vid körning i stället för att vara fastlåsta i en klasshierarki.

## Inbyggt i Java

Det här är exakt hur strömklasserna i `java.io` fungerar:

```java
InputStream stream = new ByteArrayInputStream(compressedBytes);
stream = new GZIPInputStream(stream);   // Slår in: lägger till dekomprimering
var reader = new BufferedReader(new InputStreamReader(stream, StandardCharsets.UTF_8));   // Slår in igen: tecken och buffring
System.out.println(reader.readLine());
```

Varje lager omsluter det förra och lägger till en egen funktion, precis som `SmsDecorator` gjorde ovan. Här kommer bytena från minnet för att exemplet ska kunna köras som det står. Med en fil byter du första raden mot `new FileInputStream("data.gz")`.

Lager på lager, som när man klär sig i november.

## TL;DR

Decorator slår in ett objekt i ett annat objekt med samma interface, lägger till beteende och skickar vidare. Funktionalitet byggs upp genom att kombinera lager vid körning, inte genom en fast klasshierarki. Strömmarna i `java.io` är samma mönster.
