---
title: Namngivning och läsbarhet
description: "Namngivning är det billigaste och kraftfullaste verktyget för läsbar kod. Variabler, booleans, metoder, klasser och kommentarer som berättar varför."
parent: Ren kod
nav_order: 30
---

# Namngivning och läsbarhet

Du öppnar en kollegas kod för att fixa en bugg och ser det här:

```java
public static BigDecimal calc(BigDecimal a, boolean b, int c) {
    BigDecimal x = a;
    if (b) x = x.subtract(x.multiply(new BigDecimal("0.1")));
    if (c > 5) x = x.subtract(x.multiply(new BigDecimal("0.05")));
    return x;
}
```

Vad gör den? Du vet att den räknar ut något, att `b` påverkar resultatet och att `5` betyder något speciellt. Men vad? Det går inte att säga utan att gräva i resten av systemet. Det här är koden du möter på ditt första jobb, skriven av någon med bråttom som tänkte "jag förstår ju vad det är". Och det stämde, i tre veckor.

Här är samma beräkning med namn:

```java
private static final BigDecimal REGULAR_CUSTOMER_RATE = new BigDecimal("0.1");
private static final BigDecimal LOYALTY_BONUS_RATE = new BigDecimal("0.05");
private static final int MIN_ORDERS_FOR_LOYALTY_BONUS = 5;

public static BigDecimal calculateFinalPrice(BigDecimal basePrice, boolean isRegularCustomer, int previousOrderCount) {
    BigDecimal price = basePrice;
    if (isRegularCustomer) price = price.subtract(price.multiply(REGULAR_CUSTOMER_RATE));
    if (previousOrderCount > MIN_ORDERS_FOR_LOYALTY_BONUS) price = price.subtract(price.multiply(LOYALTY_BONUS_RATE));
    return price;
}
```

Vi körde båda med 1000 kr, stamkund och sex tidigare beställningar. Båda ger `855.000`, alltså 855. (`BigDecimal` minns hur många decimaler den har, därför står det tre nollor.) Beräkningen är densamma, men nu går den att läsa.

## När du läst detta ska du kunna

- Namnge variabler, booleans, metoder och klasser så att de berättar vad de är
- Känna igen namn som döljer sidoeffekter eller för stora ansvar
- Avgöra när en kommentar behövs och när namnet borde göra jobbet

## Varför namn spelar roll

Kod läses betydligt oftare än den skrivs. Varje gång kostar dåliga namn tid och risk för feltolkning. Mjukvaruteam talar om *kognitiv belastning*: hur mycket hjärnan måste hålla i luften för att förstå koden. Ett bra namn kostar ingenting att skriva och sparar minuter varje gång någon läser det.

I Java gäller dessutom konventionerna: klasser i `PascalCase`, metoder och variabler i `camelCase`, konstanter i `VERSALER_MED_UNDERSTRECK`. Alla Java-utvecklare läser koden med de reglerna i huvudet, så bryter du mot dem har du lagt till brus.

## Variabler

Namnge det du lagrar, inte hur det ser ut:

```java
String s = "Kalle"; int n = 0; boolean f = false; BigDecimal d = BigDecimal.ZERO;
```

Hjärnan måste nu hålla en mappning: "s är kunden, n är antalet, f är... vad var f?" Det är så buggar uppstår, genom missförstånd snarare än syntaxfel.

```java
String customerName = s; int itemCount = n; boolean isDiscountApplied = f; BigDecimal orderTotal = d;
```

### Booleans ställer en fråga

Namnge en `boolean` så att den låter som en ja/nej-fråga:

```java
boolean active = true;               // Aktivt i vilken mening? Pågående? Aktiverat?
boolean isAccountActive = active;    // Svaret på "är kontot aktivt?" är sant eller falskt
```

Bra mönster: `isActive`, `hasPermission`, `canCheckout`, `wasSuccessful`, `hasPaidInvoice`. Java-konventionen för en getter till en boolean är också `isActive()`, inte `getActive()`.

### Magiska tal får namn

Ett tal i logiken ska ha ett namn som säger både vad det är och varför det finns, som `MIN_ORDERS_FOR_LOYALTY_BONUS` ovan. Se även [Code smells](code-smells.md#3-magiska-tal).

## Metoder

### Namnet är ett löfte

När du anropar `submitOrder(order)` förväntar du dig att ordern skickas in. Om metoden också skickar ett mejl, loggar och uppdaterar lagret har den brutit sitt löfte. Det är oväntade sidoeffekter, och där gömmer sig de svåraste buggarna.

```java
public void process(Order order) { }                         // Löftet är oklart
public BigDecimal get() { return BigDecimal.ZERO; }
public boolean check(String s) { return s.length() > 0; }

public void submitOrder(Order order) { }                     // Löftet är tydligt
public BigDecimal calculateFinalPrice(BigDecimal basePrice) { return basePrice; }
public boolean isValidEmail(String email) { return email.contains("@"); }
```

Börja med ett verb: `calculate`, `validate`, `send`, `apply`, `add`, `remove`. Undvik `process`, `handle` och `manage`, för de lovar ingenting konkret.

### "And" i namnet är en varningssignal

```java
public void validateAndSaveAndNotify(Order order) { }   // Gör den två saker? Tre?

public boolean validateOrder(Order order) { return true; }   // Tre metoder med ett ansvar var
public void saveOrder(Order order) { }
public void notifyCustomer(Order order) { }
```

En metod som är svår att namnge gör troligen för mycket. Hur du delar upp den står i [Refaktorering](refactoring.md).

## Klasser

Klassnamnet berättar vad klassen vet och ansvarar för:

```java
class OrderManager { }                // Vad "managar" den? Allt?
class Helper { }
class Utils { }

class OrderPriceCalculator { }        // Avgränsat ansvar
class CustomerEmailValidator { }
class ShoppingCart { }
```

Läs namnet högt. "En `ShoppingCart` håller reda på vad kunden har lagt i sin varukorg" är tydligt. "En `OrderManager` hanterar orders" är det inte: skickar, sparar eller validerar den? Diffusa klassnamn leder till diffusa klasser som gör för mycket.

## Kommentarer: berätta varför

Koden visar *vad* den gör. Då behövs ingen kommentar som säger samma sak:

```java
// Kontrollera om e-posten innehåller @
return email.contains("@");
```

Det är brus. En kommentar behövs för *varför*, för det är ett beslut du tog som koden inte kan berätta själv:

```java
final BigDecimal VAT_RATE = new BigDecimal("0.25");
BigDecimal basePrice = new BigDecimal("100");

// Momsen läggs till sist, annars påverkar rabatterna fel belopp
BigDecimal finalPrice = basePrice.multiply(BigDecimal.ONE.add(VAT_RATE));
```

Regeln: försök först skriva om koden tills den inte behöver en förklaring. Byt namn, bryt ut en metod, inför en konstant. Är det fortfarande oklart: skriv en kommentar om varför.

## Övningar

1. Hitta tre metoder i ett eget projekt vars namn börjar med `process`, `handle` eller `manage`. Byt namn så att namnet lovar något konkret.
2. Hitta en `boolean`-variabel som inte låter som en fråga. Byt namn.
3. Läs igenom dina kommentarer. Hur många förklarar *vad*? Försök ta bort dem genom att byta namn.

## Nästa steg

Bra namn är första steget i [Refaktorering](refactoring.md), där du ändrar strukturen utan att ändra beteendet.
