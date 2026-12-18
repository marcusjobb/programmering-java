---
title: "if / else"
description: "Med else får programmet en andra väg, och med else if bygger du en hel stege av val."
author: Marcus Ackre Medina
parent: If
nav_order: 10
---
# if / else

Vad händer om svaret är nej? Det vore ju tråkigt om programmet bara satt där och teg. Med `else` får programmet en andra väg, och med `else if` kan du bygga en hel stege av val.

## När du läst detta ska du kunna

- Förklara vad `else` och `else if` gör i Java.
- Välja mellan en enkel `if`-`else` och en `else if`-kedja.
- Läsa och skriva kodexempel som fattar beslut med flera villkor.
- Se när en kedja blivit så lång att en `switch` är bättre.

## TL;DR

`else` är den alternativa vägen när `if`-villkoret är falskt, och den har aldrig något eget villkor. `else if` låter dig testa flera villkor i ordning: den första som är sann vinner, resten hoppas över. Håll kedjorna korta, annars blir koden svår att läsa.

## else: den alternativa vägen

`else` är ett nyckelord som definierar ett kodblock som körs när `if`-villkoret är falskt. Programmet hoppar över blocket i `if` och kör blocket i `else` i stället. Ett `else` måste alltid följa direkt på en `if` och kan inte användas utanför den.

```java
int number = -5;
if (number >= 0) {
    System.out.println("Numret är positivt");
} else {
    System.out.println("Numret är negativt");
}
```

Här är `number` satt till -5. Eftersom -5 är mindre än 0 blir `if`-villkoret falskt, och programmet skriver ut "Numret är negativt".

La du märke till att `else` aldrig har något eget villkor? Den tar hand om allt som blev över.

## else if: flera villkor i ordning

`else if` är en förlängning av samma sats. Villkoren utvärderas uppifrån och ned, och bara kodblocket för det första sanna villkoret körs. Är inget villkor sant körs det avslutande `else`, om det finns ett.

Det passar bra för betygsberäkning, validering av indata, menyval och för att anpassa något efter tid på dygnet.

## Exempelkod: else if i en berättelse

### Betygsberäkning

```java
int score = 75;
if (score >= 90) {
    System.out.println("A");
} else if (score >= 80) {
    System.out.println("B");
} else if (score >= 70) {
    System.out.println("C");
} else if (score >= 60) {
    System.out.println("D");
} else {
    System.out.println("F");
}
```

I denna kodexempel berättar vi historien om hur vi tilldelar betyg till en elev baserat på deras poäng.

### Validering

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("Vänligen ange din ålder:");
        int age = scanner.nextInt();

        if (age < 0) {
            System.out.println("Åldern kan inte vara negativ.");
        } else if (age < 3) {
            System.out.println("Barnrumpa, du är för söt!");
        } else if (age < 18) {
            System.out.println("Ung och full av energi!");
        } else if (age < 40) {
            System.out.println("Medelålders och i sin bästa form!");
        } else if (age < 60) {
            System.out.println("Gamling, men fortfarande aktiv!");
        } else if (age < 100) {
            System.out.println("Jisses, du är gammal!");
        } else {
            System.out.println("Du är uråldrig! Respekt!");
        }

        scanner.close();
    }
}
```

I detta kodexempel berättar vi historien om hur vi validerar åldersinmatning och ger passande meddelanden beroende på åldersintervall.

### Menyval

```java
System.out.println("Välj ett alternativ:");
System.out.println("1. Visa saldo");
System.out.println("2. Gör en insättning");
System.out.println("3. Gör ett uttag");
int choice = Integer.parseInt(System.console().readLine());
if (choice == 1) {
    // Visa saldo
} else if (choice == 2) {
    // Gör en insättning
} else if (choice == 3) {
    // Gör ett uttag
} else {
    System.out.println("Ogiltigt val");
}
```

I detta kodexempel berättar vi historien om hur vi hanterar användarens menyval och utför olika åtgärder baserat på deras val.

### Datum- och tidshantering

```java
import java.time.LocalTime;

LocalTime nu = LocalTime.now();
if (nu.getHour() < 12) {
    System.out.println("God morgon!");
} else if (nu.getHour() < 18) {
    System.out.println("God eftermiddag!");
} else {
    System.out.println("God kväll!");
}
```

I detta kodexempel berättar vi historien om hur vi hanterar aktuell tid och hälsar användare med lämpliga hälsningar baserat på tiden på dygnet.

Glöm inte att ordningen spelar roll: den första som är sann vinner, resten får inte ens säga något.

## Fördelar och begränsningar

- **Beslutsfattande:** du kan göra olika saker beroende på om ett villkor är sant eller falskt, och bygga ut med fler villkor när det behövs.
- **Läsbarhet:** långa `else if`-kedjor blir svåra att underhålla. Behöver du många val mot samma värde är en `switch` ofta bättre, och blir det riktigt stort kan en tabell eller en `Map` vara svaret.
- **Ordningen spelar roll:** lägg det mest specifika villkoret först.

## Termer

| Term | Förklaring |
| ---- | ---------- |
| else | Nyckelord som ger en alternativ kodväg när `if`-villkoret är falskt. Har inget eget villkor. |
| else if | Ett extra villkor som prövas när alla tidigare villkor var falska. |
| if | Nyckelord som kör ett kodblock om villkoret är sant. |
| Kodblock | En grupp instruktioner innanför `{ }`. |
| Villkor | En logisk fråga som blir antingen sann eller falsk. |
| Validering | Att kontrollera att indata uppfyller givna kriterier. |
| Menyval | En uppsättning alternativ som användaren väljer mellan. |

## Slutsats

`else` och `else if` ger programmet möjlighet att fatta beslut och hantera olika fall. Använd dem balanserat: korta kedjor är lätta att läsa, långa kedjor ber om en `switch`.

## Obligatorisk dad-joke

Varför gillar programmerare att använda else if?

För att de har så många val i livet och villkorlig kärlek är bara en av dem! 😄
