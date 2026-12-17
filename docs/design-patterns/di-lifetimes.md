---
title: "Livstider och captive dependency"
description: "En tjänst får aldrig leva längre än något den beror på. Bryter du mot det får en singleton en varukorg som tillhör alla gäster."
parent: Designmönster
nav_order: 28
---

# Livstider och captive dependency

## När du läst detta ska du kunna

- Förklara vad en captive dependency är och varför den inte syns i ett test
- Kontrollera livstiderna vid start så att felet upptäcks direkt
- Välja livstid utifrån tumregeln om att aldrig leva längre än det du beror på

Den här sidan handlar om vad som händer när två livstider möts. En DI-container ger varje tjänst en livstid:

| Livstid | Betyder |
|---|---|
| Singleton | En instans för hela programmet |
| Scoped | En instans per "omgång", till exempel per förfrågan eller per gäst |
| Transient | En ny instans varje gång någon ber om den |

Spring, Guice och Jakarta CDI har egna ord och egna regler för det här. Eftersom de inte finns i boken än har jag inte kört något exempel med dem (ej kontrollerat), och därför bygger vi en liten container själva. Den gör bara det som behövs för att se felet, och den är ingen ersättning för en riktig.

## Den delade varukorgen

Fjällstugans webbshop får en varukorg. Varje gäst har sin egen, så den registreras som *scoped*, en per gäst:

**`BookingCart.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class BookingCart {
    private final List<String> items = new ArrayList<>();

    public void add(String item) {
        items.add(item);
    }

    public List<String> items() {
        return List.copyOf(items);
    }
}
```

`CheckoutService` lägger saker i varukorgen. Den har inga egna fält förutom varukorgen, så någon tänker: "den har ju inget eget tillstånd, singleton räcker".

**`CheckoutService.java`**

```java
import java.util.List;

public class CheckoutService {
    private final BookingCart cart;

    public CheckoutService(BookingCart cart) {
        this.cart = cart;
    }

    public void add(String item) {
        cart.add(item);
    }

    public List<String> items() {
        return cart.items();
    }
}
```

## Containern

Livstiderna är en enum:

**`Lifetime.java`**

```java
public enum Lifetime { SINGLETON, SCOPED, TRANSIENT }
```

Containern känner till tre saker: hur varje typ byggs (ett *recept*), hur länge instansen får leva, och vilken omgång (`Scope`) som frågar. Singletons byggs alltid från roten, eftersom de ska leva längre än varje enskild omgång. Det är där felet uppstår:

**`LifetimeContainer.java`**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

// En liten container med tre livstider. Syftet är att se vad en riktig container gör, inte att ersätta den.
public final class LifetimeContainer {
    private record Registration(Lifetime lifetime, Function<Scope, ?> recipe) { }

    private final Map<Class<?>, Registration> registrations = new HashMap<>();
    private final Map<Class<?>, Object> singletons = new HashMap<>();
    private final Scope root = new Scope();
    private final boolean validateScopes;
    private String buildingSingleton;   // vilken singleton som byggs just nu

    public LifetimeContainer(boolean validateScopes) {
        this.validateScopes = validateScopes;
    }

    public <T> void register(Class<T> type, Lifetime lifetime, Function<Scope, ? extends T> recipe) {
        registrations.put(type, new Registration(lifetime, recipe));
    }

    public Scope createScope() {
        return new Scope();
    }

    // Motsvarar "kontrollera vid start": bygg allt en gång så att felen kommer direkt.
    public void verify() {
        for (Class<?> type : registrations.keySet()) {
            createScope().get(type);
        }
    }

    public final class Scope {
        private final Map<Class<?>, Object> scoped = new HashMap<>();

        public <T> T get(Class<T> type) {
            Registration registration = registrations.get(type);
            if (registration == null) {
                throw new IllegalStateException("Ingen registrering för " + type.getSimpleName());
            }
            Object instance = switch (registration.lifetime()) {
                case TRANSIENT -> registration.recipe().apply(this);
                case SCOPED -> {
                    if (this == root && validateScopes) {
                        throw new IllegalStateException("Cannot consume scoped service '" + type.getSimpleName()
                                + "' from singleton '" + buildingSingleton + "'.");
                    }
                    Object existing = scoped.get(type);
                    if (existing == null) {
                        existing = registration.recipe().apply(this);
                        scoped.put(type, existing);
                    }
                    yield existing;
                }
                case SINGLETON -> {
                    Object existing = singletons.get(type);
                    if (existing == null) {
                        String previous = buildingSingleton;
                        buildingSingleton = type.getSimpleName();
                        try {
                            existing = registration.recipe().apply(root);   // singletons byggs alltid från roten
                        } finally {
                            buildingSingleton = previous;
                        }
                        singletons.put(type, existing);
                    }
                    yield existing;
                }
            };
            return type.cast(instance);
        }
    }
}
```

Det är den delen som är poängen: en `SCOPED`-tjänst som efterfrågas från roten tillhör ingen gäst, den blir rotens egen. Två saker att veta om koden. `Scope` är en inre klass, så den når containerns register. Och containern är inte trådsäker, vilket en riktig måste vara.

## Den delade varukorgen, live

Tre gäster kommer, och varje gäst får ett eget scope. Så här ser `main` ut, med validering avstängd:

**`LifetimeDemo.java`**

```java
import java.util.List;

public class LifetimeDemo {
    public static void main(String[] args) {
        boolean validate = args.length > 0 && args[0].equals("validate");
        boolean fixed = args.length > 1 && args[1].equals("fixed");

        var container = new LifetimeContainer(validate);
        container.register(BookingCart.class, Lifetime.SCOPED, scope -> new BookingCart());   // en varukorg per gäst
        container.register(CheckoutService.class, fixed ? Lifetime.SCOPED : Lifetime.SINGLETON,   // "den har ju inget eget tillstånd ..."
                scope -> new CheckoutService(scope.get(BookingCart.class)));

        if (validate) {
            container.verify();
        }

        for (String guest : List.of("Kalle", "Pelle", "Tjalle")) {
            var scope = container.createScope();
            var checkout = scope.get(CheckoutService.class);
            checkout.add(guest + "s stuga");
            System.out.println(String.format("%-7s ser i sin varukorg: %s", guest, String.join(", ", checkout.items())));
        }
    }
}
```

Kör programmet utan argument:

```text
Kalle   ser i sin varukorg: Kalles stuga
Pelle   ser i sin varukorg: Kalles stuga, Pelles stuga
Tjalle  ser i sin varukorg: Kalles stuga, Pelles stuga, Tjalles stuga
```

Pelle ser Kalles stuga. I en riktig webbshop ser Pelle Kalles namn, adress och betalning.

Det här är en **captive dependency**. Singleton-tjänsten skapas *en* gång, och då får den *en* varukorg. Den håller sedan fast i den resten av programmets liv, oavsett hur många scopes som kommer och går. `CheckoutService` hade inget eget tillstånd, men den *höll i* någon annans.

## En rad som räddar dig

Containern kan upptäcka felet, men bara om du ber om det. I vår container är det `validateScopes` och `verify()`. Kör med `validate` som argument:

```text
Exception in thread "main" java.lang.IllegalStateException: Cannot consume scoped service 'BookingCart' from singleton 'CheckoutService'.
```

Det är exakt vad du vill ha: ett fel vid start på din egen dator, i stället för ett dataläckage i produktion. De färdiga containrarna har ofta liknande kontroller, men om de är påslagna som standard och var du slår på dem skiljer sig åt, så läs i dokumentationen för den du använder (ej kontrollerat här). Uppstår felet bara i en kodväg som aldrig körs medan du utvecklar, hittar du det först när det är för sent. Anropa därför kontrollen själv i ett test av din composition root.

Rättningen är att ge `CheckoutService` samma livstid som det den håller i. Kör med `validate fixed`:

```text
Kalle   ser i sin varukorg: Kalles stuga
Pelle   ser i sin varukorg: Pelles stuga
Tjalle  ser i sin varukorg: Tjalles stuga
```

## Tumregeln

**En tjänst får aldrig leva längre än något den beror på.**

| Tjänsten är | Får bero på |
|---|---|
| Singleton | Singleton |
| Scoped | Scoped och singleton |
| Transient | Allt, men den lever i praktiken lika länge som den som håller i den |

Två saker värda att lägga på minnet. Valideringen i vår container fångar scoped-i-singleton, men inte en transient med tillstånd som en singleton håller i. Transienten skapas då en gång och blir i praktiken en singleton. Och en delad databasanslutning eller en delad `EntityManager` i en singleton är samma fel i ny förpackning: de hör till en förfrågan, inte till hela programmet.

Samma logik gäller `static`. En `static` lista som innehåller data som ändras delas av alla, precis som singletonen ovan. Se [Singleton: fällan](singleton-trap.md).

## Prova själv

Vilken livstid skulle du ge en `PriceCalculator` som bara har oföränderliga regler, en repository-klass som använder en databasanslutning per förfrågan, och en kvittoskrivare utan tillstånd? Motivera.

<details>
<summary>Lösningsförslag</summary>

`PriceCalculator`: singleton. Den har inget tillstånd som ändras, och reglerna är desamma för alla. Repositoryt: scoped, eftersom anslutningen är det och repositoryt inte får leva längre än den. Kvittoskrivaren: transient eller singleton, båda fungerar eftersom den inte har något tillstånd. Transient är det säkraste standardvalet.

</details>

## TL;DR

Containern skapar objekt, och varje registrering har en livstid. Låt en tjänst aldrig leva längre än något den beror på: en singleton som tar emot en scoped tjänst blir en captive dependency och delar en gäst-bunden sak mellan alla. Kontrollera livstiderna vid start, så får du felet innan någon gäst gör det.
