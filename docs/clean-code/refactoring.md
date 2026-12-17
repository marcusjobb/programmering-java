---
title: Refaktorering
description: "Refaktorering är att ändra hur koden ser ut utan att ändra vad den gör. Rename, Extract Method, konstanter, vakter och flagg-argument, med utskriften som kontroll."
parent: Ren kod
nav_order: 40
---

# Refaktorering

Refaktorering är att ändra hur koden ser ut utan att ändra vad den gör. Det är den viktigaste regeln på hela sidan. Efter varje steg ska programmet bete sig exakt som innan.

## Verkstaden Hjulet

Verkstaden Hjulet på Hisingen har ett bokningssystem som växt fram under åtta år. Nils, som är mekaniker och skriver snabb kod, räknar ut vad en servicetid kostar i en enda metod. Elin är nyanställd utvecklare och ska få ordning på den. Det här är metoden:

```java
package refactor;

import java.math.BigDecimal;

public final class Step0Original {
    private Step0Original() {
    }

    public static BigDecimal calculateEverything(BigDecimal x, BigDecimal p, boolean v) {
        BigDecimal t = x.multiply(new BigDecimal("650"));
        t = t.add(p);
        if (v) t = t.multiply(new BigDecimal("0.9"));
        t = t.multiply(new BigDecimal("1.25"));
        System.out.println("Att betala: " + t);
        return t;
    }
}
```

Arbetstid kostar 650 kr per timme, delar läggs till, stamkunder får 10 procent och momsen är 25 procent. Det vet Nils. Ingen annan vet.

## När du läst detta ska du kunna

- Förklara skillnaden mellan refaktorering och ändrat beteende
- Använda Rename, konstanter och Extract Method i små steg
- Ersätta djup nästling med vakter och boolean-argument med två metoder
- Kontrollera att beteendet är oförändrat

## Regeln

Om beteendet ändras har du inte refaktorerat. Du har ändrat programmet, och det är ett annat sorts arbete. Därför gör du bara **ett** av två saker åt gången: refaktorerar (beteendet ska vara detsamma) eller ändrar beteende (en bugg eller en ny funktion). Blanda dem inte.

Det är också därför du behöver ett säkerhetsnät. Refaktorering utan tester är som att jonglera med motorsågar: det går, men det rekommenderas inte. Arbetsflödet:

1. Kontrollera att det finns tester eller en annan kontroll, och att de är gröna.
2. Gör **en** liten ändring.
3. Kör kontrollen igen. Fortfarande grön?
4. Upprepa från steg 2. Blir något rött: ångra det steget och gör det mindre.

Har du inga tester än är den billigaste kontrollen att köra före- och efterversionen mot samma indata och jämföra. Det gör vi längst ner på sidan. Hur du skriver riktiga tester står i [TDD](../testing/tdd.md).

## Steg 1: Rename

Byt namn innan du gör något annat. Det är ofarligt och ger mest. Använd editorns Rename-funktion (⚠️ ej kontrollerat här: F2 i VS Code, Shift+F6 i IntelliJ IDEA, Alt+Shift+R i Eclipse), så uppdateras alla ställen där namnet används.

```java
public static BigDecimal calculateEverything(BigDecimal hours, BigDecimal partsCost, boolean isRegularCustomer) {
    BigDecimal total = hours.multiply(new BigDecimal("650"));
    total = total.add(partsCost);
    if (isRegularCustomer) total = total.multiply(new BigDecimal("0.9"));
    total = total.multiply(new BigDecimal("1.25"));
    System.out.println("Att betala: " + total);
    return total;
}
```

`x`, `p`, `v` och `t` har blivit `hours`, `partsCost`, `isRegularCustomer` och `total`. Mer om namn i [Namngivning och läsbarhet](naming-and-readability.md).

## Steg 2: Magiska tal blir konstanter

```java
private static final BigDecimal HOURLY_RATE = new BigDecimal("650");
private static final BigDecimal REGULAR_CUSTOMER_FACTOR = new BigDecimal("0.9");
private static final BigDecimal VAT_FACTOR = new BigDecimal("1.25");

public static BigDecimal calculateEverything(BigDecimal hours, BigDecimal partsCost, boolean isRegularCustomer) {
    BigDecimal total = hours.multiply(HOURLY_RATE);
    total = total.add(partsCost);
    if (isRegularCustomer) total = total.multiply(REGULAR_CUSTOMER_FACTOR);
    total = total.multiply(VAT_FACTOR);
    System.out.println("Att betala: " + total);
    return total;
}
```

Nu står timpriset på ett ställe. Ändras det till 700 kr rör du en rad.

## Steg 3: Extract Method

Extract Method betyder att du flyttar en del av en metod till en egen metod med ett namn som säger vad den gör. Så här gör du:

1. Markera en del av metoden som gör en tydlig sak.
2. Flytta den till en ny metod.
3. Ge metoden ett namn som beskriver *vad* den gör, inte *hur*.
4. Anropa den nya metoden där koden satt.
5. Kontrollera beteendet.

I IntelliJ IDEA och Eclipse finns det som kommandot *Extract Method* (⚠️ ej kontrollerat här: i IntelliJ under Refactor, i Eclipse under Refactor-menyn). Resultatet blir:

```java
private static final BigDecimal HOURLY_RATE = new BigDecimal("650");
private static final BigDecimal REGULAR_CUSTOMER_FACTOR = new BigDecimal("0.9");
private static final BigDecimal VAT_FACTOR = new BigDecimal("1.25");

public static BigDecimal calculateEverything(BigDecimal hours, BigDecimal partsCost, boolean isRegularCustomer) {
    BigDecimal total = calculatePriceExcludingVat(hours, partsCost, isRegularCustomer);
    total = addVat(total);
    printTotal(total);
    return total;
}

private static BigDecimal calculatePriceExcludingVat(BigDecimal hours, BigDecimal partsCost, boolean isRegularCustomer) {
    BigDecimal total = hours.multiply(HOURLY_RATE).add(partsCost);
    return isRegularCustomer ? total.multiply(REGULAR_CUSTOMER_FACTOR) : total;
}

private static BigDecimal addVat(BigDecimal amount) {
    return amount.multiply(VAT_FACTOR);
}

private static void printTotal(BigDecimal total) {
    System.out.println("Att betala: " + total);
}
```

Huvudmetoden läser nu som en innehållsförteckning: räkna ut priset, lägg på moms, skriv ut. Nils tittar över axeln och säger: "Det var det jag menade."

Mer om rätt storlek: en metod ska göra en sak, och kan du beskriva den bara med ordet "och" är den för stor. Och en metod ska bara ligga på en abstraktionsnivå: antingen berättar den vad som händer på hög nivå, eller gör detaljerna, inte båda.

## Fler tekniker

### Vakter i stället för djup nästling

Djup nästling gömmer regeln. Här ligger `return new BigDecimal("0.1")` tre nivåer in:

```java
package refactor;

public record Customer(boolean isPremium) {
}
```

```java
package refactor;

public record Order(Customer customer) {
}
```

```java
package refactor;

import java.math.BigDecimal;

public final class Discounts {
    private Discounts() {
    }

    // Före: själva regeln ligger tre nivåer in
    public static BigDecimal getDiscountNested(Order order) {
        if (order != null) {
            if (order.customer() != null) {
                if (order.customer().isPremium()) {
                    return new BigDecimal("0.1");
                }
            }
        }
        return BigDecimal.ZERO;
    }

    // Efter: vakter först, regeln sist
    public static BigDecimal getDiscount(Order order) {
        if (order == null || order.customer() == null) return BigDecimal.ZERO;
        if (!order.customer().isPremium()) return BigDecimal.ZERO;

        return new BigDecimal("0.1");
    }
}
```

En *vakt* (guard clause) hanterar fel- och gränsfall direkt och lämnar metoden tidigt. Den lyckliga vägen hamnar längst ner utan indragning. Vi körde båda versionerna med `null`, en order utan kund, en kund utan premium och en premiumkund, och de gav samma svar i alla fyra fallen (0, 0, 0 och 0.1).

*Skillnad mot C#:* Java har ingen operator `?.` för null-säker åtkomst, så nullkontrollerna skrivs ut. Det gör vakterna ännu mer värda: utan dem blir nästlingen snabbt djup. Ett alternativ är `Optional`, men för ett så här litet fall är en vakt enklare.

### Boolean-argument blir två metoder

```java
package refactor;

public final class Mailer {
    private Mailer() {
    }

    // Före: vad betyder true?
    public static void sendEmail(String to, boolean express) {
        if (express)
            System.out.println("Till " + to + ": Din beställning är på väg, express!");
        else
            System.out.println("Till " + to + ": Vi har tagit emot din beställning.");
    }

    // Efter: anropet berättar vad som händer
    public static void sendExpressConfirmation(String to) {
        System.out.println("Till " + to + ": Din beställning är på väg, express!");
    }

    public static void sendStandardConfirmation(String to) {
        System.out.println("Till " + to + ": Vi har tagit emot din beställning.");
    }
}
```

`sendEmail("a@x.se", true)` kräver att du hoppar till metoden för att förstå vad `true` betyder. Ett boolean-argument betyder ofta att metoden gör två saker.

### Command och query hålls isär

En metod ska antingen ändra något (*command*, returnerar oftast `void`) eller svara på något (*query*, ändrar inget). En metod som heter `getAndSaveTotal` och gör båda är oförutsägbar och svår att testa. Dela den i `saveOrder` och `calculateTotal`, så kan du anropa `calculateTotal` hur många gånger du vill utan biverkningar.

## Kontrollen: före mot efter

Så här gör Elin för att bevisa att inget ändrats. Hjälpmetoden kör en version och fångar både det som returneras och det som skrivs ut. Sedan jämförs före och efter för ett antal indata. Först ett gränssnitt för "en prismetod" och en liten record för resultatet, var och en i sin fil:

```java
package refactor;

import java.math.BigDecimal;

@FunctionalInterface
public interface PriceMethod {
    BigDecimal calculate(BigDecimal hours, BigDecimal parts, boolean regular);
}
```

```java
package refactor;

import java.math.BigDecimal;

public record RunResult(BigDecimal result, String output) {
}
```

```java
package refactor;

import java.io.ByteArrayOutputStream;
import java.io.PrintStream;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;

public final class Compare {
    private Compare() {
    }

    // Kör en metod och fånga både returvärdet och det som skrevs ut
    public static RunResult run(PriceMethod method, BigDecimal hours, BigDecimal parts, boolean regular) {
        PrintStream original = System.out;
        var buffer = new ByteArrayOutputStream();
        System.setOut(new PrintStream(buffer, true, StandardCharsets.UTF_8));
        try {
            BigDecimal result = method.calculate(hours, parts, regular);
            return new RunResult(result, buffer.toString(StandardCharsets.UTF_8));
        } finally {
            System.setOut(original);
        }
    }

    public static boolean sameBehavior(PriceMethod before, PriceMethod after) {
        String[] hoursToTry = {"0", "0.5", "1", "2.5"};
        String[] partsToTry = {"0", "199.90", "1000"};

        for (String hours : hoursToTry) {
            for (String parts : partsToTry) {
                for (boolean regular : new boolean[] {false, true}) {
                    var h = new BigDecimal(hours);
                    var p = new BigDecimal(parts);
                    if (!run(before, h, p, regular).equals(run(after, h, p, regular)))
                        return false;
                }
            }
        }
        return true;
    }
}
```

`RunResult` är en record, så `equals` jämför både returvärdet och utskriften. Notera att `BigDecimal.equals` även jämför antalet decimaler (`25` är inte lika med `25.00`), så den här kontrollen är strängare än att bara jämföra beloppen. Det är bra här: vi vill upptäcka alla skillnader.

Varje steg ligger i en egen klass (`Step0Original`, `Step1Renamed`, `Step2Constants`, `Step3Extracted`), så att före- och efterversionen kan köras sida vid sida. Efter varje steg körs:

```java
System.out.println(Compare.sameBehavior(Step0Original::calculateEverything, Step1Renamed::calculateEverything));
```

Vi körde jämförelsen för alla tre stegen (`Step1Renamed`, `Step2Constants`, `Step3Extracted`) och fick `true` varje gång. Som negativ kontroll körde vi en version med omvänd stamkundsflagga, `!isRegularCustomer`, och fick `false`. Då vet vi att jämförelsen faktiskt upptäcker en ändring.

Det här är ett nödbehelv. Det täcker bara de indata du provar, och det jämför ingenting om du inte tänkt på ett gränsfall. Riktiga tester är bättre. Men det är mycket bättre än att tro.

## Vanliga misstag

- **Fixa en bugg och refaktorera samtidigt.** Du vet inte längre vad som ändrade beteendet.
- **Byta namn på allt på en gång.** Ett namn i taget, och kontrollera.
- **Lägga till funktionalitet "på vägen".** Det är omskrivning, inte refaktorering.
- **Refaktorera utan någon kontroll alls.** Skriv minst ett test, eller jämförelsen ovan, innan du börjar.
- **Städa mer än du behöver.** Se [Vad dålig kod kostar](what-bad-code-costs.md) för hur du prioriterar.

## Övningar

1. Ta `book` från [Vad dålig kod kostar](what-bad-code-costs.md). Gör bara Rename. Jämför före och efter.
2. Bryt ut prisberäkningen i en egen metod som inte skriver till konsolen eller sparar något.
3. Skriv jämförelsen ovan för din egen metod, och bevisa att den upptäcker en medvetet införd ändring.

## Nästa steg

[Granska det AI skriver](reviewing-ai-code.md) använder samma blick: kompilerar och ser rimlig ut räcker inte.
