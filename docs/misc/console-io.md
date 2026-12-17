---
title: "Konsol-I/O"
description: "Skriv ut med System.out och printf, läs inmatning med Scanner och dölj lösenord med System.console()."
parent: "Övrigt"
nav_order: 10
---

# Konsol-I/O

Ett program som inte kan prata med dig är en ganska tråkig dinosaurie. Här lär du datorn att säga saker (`System.out`) och att lyssna (`Scanner`).

## När du läst detta ska du kunna

- Skriva ut text och värden med `println`, `print` och `printf`
- Läsa text och tal från tangentbordet med `Scanner`
- Förklara varför `nextLine()` ibland "hoppar över" en inmatning
- Veta när `System.console()` är användbart

## Skriva ut

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hej världen!");
        int age = 25;
        System.out.println("Jag är " + age + " år gammal.");
        String name = "Marcus";
        double price = 99.99;
        System.out.printf("Mitt namn är %s och priset är %.2f kr%n", name, price);
        System.out.println("Mitt namn är %s och priset är %.2f kr".formatted(name, price));
        System.out.print("Ingen radbrytning här. ");
        System.out.println("Nu blev det en.");
        System.err.println("Så här skriver man ett felmeddelande");
    }
}
```

Utskrift:

```
Hej världen!
Jag är 25 år gammal.
Mitt namn är Marcus och priset är 99.99 kr
Mitt namn är Marcus och priset är 99.99 kr
Ingen radbrytning här. Nu blev det en.
Så här skriver man ett felmeddelande
```

- `println` skriver text och byter rad. `print` byter inte rad.
- `printf` och `formatted` fyller i platshållare: `%s` för text, `%d` för heltal, `%.2f` för decimaltal med två decimaler och `%n` för radbrytning.
- `System.err` är en egen kanal för felmeddelanden. Den hamnar oftast i samma fönster, men kan skickas någon annanstans.
- Decimaltecknet följer datorns språkinställning. På en dator inställd på svenska blir det `99,99`, på engelska `99.99`.

## Läsa inmatning med Scanner

```java
import java.util.Scanner;

public class Ask {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        System.out.print("Vad heter du? ");
        String name = in.nextLine();
        System.out.print("Hur gammal är du? ");
        int age = in.nextInt();
        in.nextLine(); // sluka radbrytningen som nextInt lämnar kvar
        System.out.print("Vad är din favoritfrukt? ");
        String fruit = in.nextLine();
        System.out.println(name + " är " + age + " och gillar " + fruit + ".");
    }
}
```

Med inmatningen `Anna`, `30` och `Banan` skrivs det ut:

```
Anna är 30 och gillar Banan.
```

### Fällan med nextInt och nextLine

`nextInt()` läser bara själva talet. Radbrytningen efter det ligger kvar i strömmen, och nästa `nextLine()` läser den som en tom rad. Därför står `in.nextLine();` ensam på en rad i exemplet. Ta bort den, så får du en tom favoritfrukt.

Det enklaste sättet att slippa fällan: läs alltid hela raden med `nextLine()` och gör om den själv.

## Felsäker inmatning

Användare skriver inte alltid ett tal. `Integer.parseInt` kastar `NumberFormatException` när texten inte är ett tal, och det kan vi fånga:

```java
import java.util.Scanner;

public class Safe {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int number;
        while (true) {
            System.out.print("Skriv ett heltal: ");
            String line = in.nextLine();
            try {
                number = Integer.parseInt(line.trim());
                break;
            } catch (NumberFormatException e) {
                System.out.println("\"" + line + "\" är inget heltal, försök igen.");
            }
        }
        System.out.println("Du skrev " + number);
    }
}
```

Med inmatningen `abc`, en tom rad och `42`:

```
Skriv ett heltal: "abc" är inget heltal, försök igen.
Skriv ett heltal: "" är inget heltal, försök igen.
Skriv ett heltal: Du skrev 42
```

## System.console

`System.console()` ger dig en `Console` med `readPassword`, som inte visar vad som skrivs. Men den finns bara om programmet körs i en riktig terminal. Körs det från en IDE eller med omdirigerad inmatning får du `null`, så kontrollera alltid:

```java
public class Pw {
    public static void main(String[] args) {
        var console = System.console();
        if (console == null) {
            System.out.println("Ingen riktig terminal, System.console() ger null.");
            return;
        }
        char[] pw = console.readPassword("Lösenord: ");
        System.out.println("Du skrev " + pw.length + " tecken");
        java.util.Arrays.fill(pw, ' ');
    }
}
```

Utskrift när programmet kördes utan terminal:

```
Ingen riktig terminal, System.console() ger null.
```

Lösenordet returneras som `char[]` och inte som `String`, så att du kan skriva över det när du är klar. En `String` ligger kvar i minnet tills skräpsamlaren hämtar den.

## Vanliga misstag

- Glömma `in.nextLine()` efter `nextInt()` (se ovan).
- Skapa en ny `Scanner` för varje inmatning. Skapa en och återanvänd den.
- Anta att `System.console()` alltid finns.

## TL;DR

- `System.out.println`, `print` och `printf` skriver ut.
- `Scanner` läser från `System.in`. Läs hela rader med `nextLine()` och gör om själv.
- `System.console()` är `null` utanför en terminal.

Vad kallar man en programmerare som inte kan sova? En stack overflow!
