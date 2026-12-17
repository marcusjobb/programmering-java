---
title: "Singleton-fällan"
description: "En klassisk Singleton ger dolda beroenden, delat föränderligt tillstånd och tester som ibland är röda. Skilj mönstret från en singleton-livstid i en DI-container."
parent: Designmönster
nav_order: 14
---

# Singleton-fällan

## När du läst detta ska du kunna

- Visa hur en föränderlig Singleton gör testerna flaky
- Förklara varför en `static` kundvagn delas av alla besökare
- Skilja Singleton-*mönstret* från en singleton-livstid i en DI-container
- Ersätta en global inställning med ett injicerat, oföränderligt objekt

[Singleton](gof/creational/singleton.md) i GoF-katalogen visar hur mönstret skrivs. Den här sidan visar vad det kostar. Först problemet, sedan lösningen.

## Inställningarna som alla delar

Webbshopen för begagnade gummiankor har inställningar: vid vilket belopp är frakten gratis? Någon tänker: det finns ju bara en uppsättning inställningar i hela butiken, då gör vi det till en Singleton.

**`GlobalSettings.java`**

```java
// Klassisk Singleton: exakt en instans, global ingång. Och föränderlig, vilket är det som ställer till det.
public final class GlobalSettings {
    private static final GlobalSettings INSTANCE = new GlobalSettings();

    private int freeShippingFrom = 500;

    private GlobalSettings() { }

    public static GlobalSettings getInstance() {
        return INSTANCE;
    }

    public int getFreeShippingFrom() {
        return freeShippingFrom;
    }

    public void setFreeShippingFrom(int freeShippingFrom) {
        this.freeShippingFrom = freeShippingFrom;
    }
}
```

Användningen är frestande enkel:

**`SingletonFreeShippingRule.java`**

```java
// Dolt beroende: konstruktorn avslöjar inte att regeln behöver inställningar.
public final class SingletonFreeShippingRule {
    public boolean isFree(int subtotal) {
        return subtotal >= GlobalSettings.getInstance().getFreeShippingFrom();
    }
}
```

Inget att skicka in, inget att konfigurera. Det är precis det som är problemet.

## Fällan, live

Två tester kör samtidigt. Det första sänker gränsen för fri frakt till 100 kr och sätter tillbaka den. Det andra kontrollerar att en order på 300 kr *inte* får fri frakt. Här är det två trådar per varv i ett vanligt `main`-program, så att du kan se felet utan en testlöpare:

**`FlakyDemo.java`**

```java
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.atomic.AtomicInteger;

public class FlakyDemo {
    public static void main(String[] args) throws InterruptedException {
        final int rounds = 300;
        var wrongAnswers = new AtomicInteger();

        for (int i = 0; i < rounds; i++) {
            var testA = new Thread(() -> {   // Test A: sänker gränsen till 100 kr
                GlobalSettings.getInstance().setFreeShippingFrom(100);
                pause(1);
                GlobalSettings.getInstance().setFreeShippingFrom(500);
            });
            var testB = new Thread(() -> {   // Test B: en order på 300 kr ska INTE få fri frakt
                pause(ThreadLocalRandom.current().nextInt(0, 4));   // "något annat som tar tid", olika långt varje gång
                if (new SingletonFreeShippingRule().isFree(300)) {
                    wrongAnswers.incrementAndGet();
                }
            });
            testA.start();
            testB.start();
            testA.join();
            testB.join();
        }
        System.out.println("Test B fick fel svar " + wrongAnswers + " av " + rounds + " gånger.");
    }

    private static void pause(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

När vi körde programmet tre gånger blev svaret 68, 78 och 68 av 300. Din siffra blir en annan, och det är en del av buggen. Ingen har ändrat koden mellan körningarna.

I ett riktigt testprojekt är det samma sak. JUnit 5 kan köra tester parallellt i samma JVM om du slår på det (`junit.jupiter.execution.parallel.enabled`). Så länge testerna delar `GlobalSettings.getInstance()` delar de också varandras ändringar. Båda testerna är rätt skrivna. Kör du dem ensamma är de gröna. Ett test som ibland är rött utan att koden ändrats kallas **flaky**.

## Varför är det ett problem?

1. **Dolt beroende.** Konstruktorn säger inte att regeln behöver inställningar. Du måste läsa hela klassen för att veta.
2. **Global föränderlig state.** Vem som helst kan ändra den, när som helst. Ingen vet vem som ändrade sist.
3. **Går inte att byta i test.** Du kan inte ge testet en egen kopia. Du delar med alla.
4. **Bryter DIP.** Klassen beror på en konkret global klass i stället för en abstraktion den fått utifrån. Se [ISP och DIP](solid/isp-dip.md).

## Lösningen: injicera inställningarna

Gör inställningarna till ett vanligt, oföränderligt objekt och ta in det i konstruktorn:

**`ShopSettings.java`**

```java
public record ShopSettings(int freeShippingFrom) { }
```

**`FreeShippingRule.java`**

```java
public final class FreeShippingRule {
    private final ShopSettings settings;

    public FreeShippingRule(ShopSettings settings) {
        this.settings = settings;
    }

    public boolean isFree(int subtotal) {
        return subtotal >= settings.freeShippingFrom();
    }
}
```

Konstruktorn berättar ärligt vad klassen behöver. Varje test skapar sitt eget objekt:

```java
var rule = new FreeShippingRule(new ShopSettings(100));
System.out.println(rule.isFree(300));   // true
```

Ett annat test kan ha gränsen 500 samtidigt, utan att de märker varandra. Kör vi samma 300 varv med ett eget `new FreeShippingRule(new ShopSettings(...))` i båda trådarna blir antalet felsvar noll, varje gång vi körde det.

## Men det finns väl singleton i DI-containrar?

Ja, och det är samma ord för två olika saker:

| | Singleton-**mönstret** | Singleton-**livstid** (DI) |
|---|---|---|
| Vad är det? | Klassen *själv* ser till att den bara finns en gång, och alla når den globalt. | En **livstid** i containern: containern skapar en instans och ger samma till alla som ber om den. |
| Hur når man den? | `GlobalSettings.getInstance()`, överallt | Via konstruktorn |
| Kan man byta i test? | Nej | Ja, bygg en egen container eller skicka in en egen instans |
| Delas mellan tester? | Ja, genom att vara `static` | Nej, varje test bygger sin egen |

Boken har ännu ingen genomgång av en färdig DI-container (Spring kommer senare). Idén går ändå att visa utan en: *en* instans är något som den som sätter ihop programmet bestämmer, inte något klassen själv framtvingar. Det är samma `ShopSettings`-objekt som skickas till alla som behöver det:

```java
// En enda instans, men det är main som bestämmer det och inte klassen.
var shared = new ShopSettings(500);
var first = new FreeShippingRule(shared);
var second = new FreeShippingRule(shared);
var other = new FreeShippingRule(new ShopSettings(100));
System.out.println(first.isFree(300) + " " + second.isFree(300) + " " + other.isFree(300));
```

```text
false false true
```

`first` och `second` delar samma inställningar, och `other` har sina egna, så ett annat test kan ha en annan gräns utan att något annat märker det. Du får det du ville ha, en delad instans i produktion, utan fällan: ingen kan byta den i ett test. En riktig container gör det här åt dig och kallar det en livstid. Hur Spring, Guice och Jakarta CDI skriver det (singleton, request, prototype och så vidare) har jag inte kontrollerat här, så det får du slå upp när du kommer dit. Men kom ihåg [tumregeln om livstider](di-lifetimes.md). En singleton som håller i något som borde finnas en per användare, som en kundvagn, är en captive dependency. Delad state hör inte hemma i en singleton.

## Och i en webbapp: den delade kundvagnen

Det här är inte bara ett testproblem. I en Java-webbapp (servlet, Spring MVC och liknande) körs alla besökares förfrågningar i *samma* JVM, så ett `static` fält delas mellan **alla kunder samtidigt**. Föreställ dig att någon, för att slippa skicka runt kundvagnen, skriver en statisk:

**`StaticCart.java`**

```java
import java.util.ArrayList;
import java.util.List;

// "Så slipper jag skicka runt kundvagnen." I en webbapp delas den av ALLA besökare.
public final class StaticCart {
    public static final List<String> ITEMS = new ArrayList<>();

    private StaticCart() { }
}
```

```java
StaticCart.ITEMS.add("Piratanka");   // Anna handlar
System.out.println("Bo ser i 'sin' kundvagn: " + String.join(", ", StaticCart.ITEMS));
```

```text
Bo ser i 'sin' kundvagn: Piratanka
```

Anna lägger en piratanka i vagnen, och Bo ser den, och kan betala för den. (Och en vanlig `ArrayList` klarar inte att flera trådar ändrar den samtidigt, så det är två fel i ett.) Fråga därför om all `static` som innehåller data som ändras: **vem delar den här?**

## När är en klassisk Singleton okej?

Nästan aldrig i din egen kod. Det finns ett rimligt undantag: ett objekt som är **oföränderligt och utan beroenden**, till exempel `String.CASE_INSENSITIVE_ORDER` eller `Collections.emptyList()`. Där finns inget att dela fel, och inget att byta i testet. Ändras objektet, eller pratar det med omvärlden (fil, nät, klocka), ska det injiceras.

När du ser `.getInstance()` i en kodgranskning, fråga: *kan jag byta ut den här i ett test?* Är svaret nej, vill du veta varför. Oftast finns det inget bra skäl, det var bara snabbast just då.

## Prova själv

Sök igenom ett projekt du har efter `static` fält som inte är `final`, och efter `.getInstance()`. För varje träff: vem delar den, och kan en annan tråd eller en annan besökare ändra den? (Ett `static final` fält som pekar på en lista går också att ändra, så titta på typen och inte bara på `final`.)

## TL;DR

Singleton-mönstret ger en global, ofta föränderlig instans: dolda beroenden, tester som blir flaky och i en webbapp delad data mellan besökare. En singleton-livstid i en DI-container är något annat, en livstid som containern styr och som injiceras i konstruktorn. Injicera oföränderliga inställningar, så skapar varje test sina egna.
