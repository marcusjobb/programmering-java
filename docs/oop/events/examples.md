---
title: Exempel
description: "Ett bankkonto som sänder ut händelser för insättningar, uttag och regelbrott, med lyssnare som lambdauttryck."
grand_parent: Objektorienterad programmering (OOP)
author: Marcus Ackre Medina
parent: Händelser i Java
nav_order: 10
---
# Exempel

Ett bankkonto behöver ofta rapportera mer än en sorts händelse: en insättning, ett uttag och några saker som gick fel på vägen. Det här exemplet visar en klass med flera händelser samtidigt, och vad som händer när en insättning bryter mot en regel.

## TL;DR

Kontot har en lista lyssnare per händelse. När något händer går kontot igenom listan och anropar varje lyssnare. Lyssnarna skickas in som lambdauttryck, så kontot behöver aldrig veta vad de gör.

## När du läst detta ska du kunna

- Bygga en klass som har flera händelser, var och en med egna lyssnare
- Registrera lyssnare med lambdauttryck
- Förklara varför kontot meddelar *vad som hände* men aldrig *vad som ska göras åt det*

## Modellen

Händelserna är: insättning, uttag, nekad insättning, nekat uttag och en insättning över gränsen 15 000 kr som flaggas för manuell granskning. Lyssnarna är `IntConsumer` (en metod som tar ett `int` och inte returnerar något), så vi slipper skriva ett eget gränssnitt per händelse. Se [Delegater](../delegates/index.md) för hur det hänger ihop.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.IntConsumer;

class Account {
    private static final int LARGE_DEPOSIT_THRESHOLD = 15000;

    // En lista lyssnare per händelse. Kontot vet inte vem som lyssnar.
    private final List<IntConsumer> deposited = new ArrayList<>();
    private final List<IntConsumer> withdrawn = new ArrayList<>();
    private final List<IntConsumer> depositRejected = new ArrayList<>();
    private final List<IntConsumer> withdrawalRejected = new ArrayList<>();
    private final List<IntConsumer> largeDepositFlagged = new ArrayList<>();

    private int balance;

    public void onDeposited(IntConsumer listener) { deposited.add(listener); }
    public void onWithdrawn(IntConsumer listener) { withdrawn.add(listener); }
    public void onDepositRejected(IntConsumer listener) { depositRejected.add(listener); }
    public void onWithdrawalRejected(IntConsumer listener) { withdrawalRejected.add(listener); }
    public void onLargeDepositFlagged(IntConsumer listener) { largeDepositFlagged.add(listener); }

    public int getBalance() { return balance; }

    public void deposit(int amount) {
        if (amount <= 0) {
            notify(depositRejected, amount);
            return;
        }
        if (amount > LARGE_DEPOSIT_THRESHOLD) {
            notify(largeDepositFlagged, amount);
        }
        balance += amount;
        notify(deposited, amount);
    }

    public void withdraw(int amount) {
        if (amount <= 0 || amount > balance) {
            notify(withdrawalRejected, amount);
            return;
        }
        balance -= amount;
        notify(withdrawn, amount);
    }

    private void notify(List<IntConsumer> listeners, int amount) {
        for (IntConsumer listener : listeners) {
            listener.accept(amount);
        }
    }
}
```

Lägg märke till namnen: `onDeposited`, `onWithdrawn`. Metoderna för att ta emot pengar heter `deposit` och `withdraw`, och händelserna som utlöses **efter** att de lyckats heter i dåtid. Det gör tydligt att händelsen betyder "det här har redan hänt", inte "gör det här nu".

## Prenumerera på flera händelser

```java
public class Main {
    public static void main(String[] args) {
        Account account = new Account();

        account.onDeposited(a -> System.out.println("Insättning på " + a + " kr."));
        account.onWithdrawn(a -> System.out.println("Uttag på " + a + " kr."));
        account.onDepositRejected(a -> System.out.println("Insättning på " + a + " kr nekad."));
        account.onWithdrawalRejected(a -> System.out.println("Uttag på " + a + " kr nekat: otillräckligt saldo eller ogiltigt belopp."));
        account.onLargeDepositFlagged(a -> System.out.println("Insättning på " + a + " kr flaggad för manuell granskning."));

        account.deposit(1000);
        account.withdraw(500);
        account.withdraw(600);
        account.deposit(-100);
        account.deposit(20000);

        System.out.println("Slutgiltigt saldo: " + account.getBalance() + " kr");
    }
}
```

### Utskrift

```text
Insättning på 1000 kr.
Uttag på 500 kr.
Uttag på 600 kr nekat: otillräckligt saldo eller ogiltigt belopp.
Insättning på -100 kr nekad.
Insättning på 20000 kr flaggad för manuell granskning.
Insättning på 20000 kr.
Slutgiltigt saldo: 20500 kr
```

Uttaget på 600 kr nekas eftersom saldot bara är 500 kr. Insättningen på 20 000 kr går igenom, men flaggas först. `Account` vet inte vad flaggningen leder till. Om den betyder en logg, ett mejl till en handläggare eller en spärr av kontot bestämmer den som lyssnar.

Sändaren beskriver *vad som hände*, aldrig *vad som ska göras åt det*. Glöm inte: kontot ropar bara "nu hände det något". Vem som lyssnar bryr det sig inte om.

## Termer

| Term | Förklaring |
|------|------------|
| Händelse | Något som har hänt i kontot, till exempel en insättning |
| Lyssnare | Kod som registreras hos kontot och körs när händelsen inträffar |
| `IntConsumer` | Färdigt funktionellt gränssnitt: tar ett `int`, returnerar inget |
| Lambdauttryck | En metod utan namn, skriven där den behövs: `a -> ...` |
