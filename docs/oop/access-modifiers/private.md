---
title: Private
description: "Private gör en klassmedlem tillgänglig bara för den klass där den är deklarerad, och är grunden för inkapsling."
grand_parent: Objektorienterad programmering (OOP)
author: Marcus Ackre Medina
parent: Åtkomstmoderator
nav_order: 20
---
# Private

Håll Dina Hemligheter Säkra i Java!

## Introduktion

I Java är `private` en åtkomstmodifikator som används för att göra en klassmedlem endast tillgänglig inom den klass där den är deklarerad. Genom att använda `private` kan vi säkerställa att vissa delar av vår klass är dolda för andra klasser och bara kan användas internt i klassen. Detta ger oss en viktig princip inom objektorienterad programmering, känd som "inkapsling," som hjälper oss att skydda och hålla våra klasser organiserade och säkra.

## Beskrivning

Genom att deklarera en klassmedlem som `private` i Java begränsar vi dess synlighet till endast den klass där den är deklarerad. Det innebär att ingen annan klass kan komma åt eller ändra denna medlem direkt. Detta ger oss kontroll över hur vår klass interagerar med andra klasser och skyddar våra interna detaljer från obehörig åtkomst.

## Exempel

Låt oss ta ett exempel där vi använder `private` för att skydda egenskaper i en klass:

```java
public class Person {
    private String name;
    private int age;
}
```

I detta exempel har vi en klass som heter `Person`. Vi har två egenskaper, `name` och `age`, som är deklarerade som `private`. Detta innebär att `name` och `age` endast är tillgängliga inom `Person`-klassen. Ingen annan klass kan direkt få åtkomst till dessa egenskaper och ändra deras värden.

För att ge åtkomst till dessa privata egenskaper brukar vi använda s.k. "getter" och "setter" metoder, som är publika metoder i klassen som ger oss möjlighet att läsa och ändra på de privata egenskaperna på ett kontrollerat sätt.

Jaja det är ju bara ett exempel. Det får räcka som Dad-Joke för den här artikeln.

```text
 ___       _______   ___
 |   |     |   _   | |   |
 |.  |     |.  |   | |.  |
 |.  |___  |.  |   | |.  |___
 |:  1   | |:  1   | |:  1   |
 |::.. . | |::.. . | |::.. . |
 `-------' `-------' `-------'

```

## Ett exempel som faktiskt går att använda

Exemplet ovan är bara en klass med dolda fält, och utan metoder kommer ingen åt dem. Det vanliga mönstret är att fältet är privat och att klassen själv bestämmer vad som får hända med det:

```java
import java.math.BigDecimal;

public class Account {
    private BigDecimal balance = BigDecimal.ZERO;

    public BigDecimal getBalance() { return balance; }

    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            System.out.println("Insättningen måste vara positiv");
            return;
        }
        balance = balance.add(amount);
    }

    public void withdraw(BigDecimal amount) {
        if (amount.compareTo(balance) > 0) {
            throw new IllegalStateException("Saldot räcker inte");
        }
        balance = balance.subtract(amount);
    }
}
```

```java
import java.math.BigDecimal;

var konto = new Account();
konto.deposit(new BigDecimal(500));
konto.deposit(new BigDecimal(-50));
System.out.println(konto.getBalance());
try {
    konto.withdraw(new BigDecimal(900));
} catch (IllegalStateException e) {
    System.out.println(e.getMessage());
}
```

```text
Insättningen måste vara positiv
500
Saldot räcker inte
```

Ingen utifrån kan sätta saldot till vad som helst, eftersom `balance` bara går att ändra via metoderna. Försöker du ändå skriva `konto.balance = ...` utanför klassen säger kompilatorn:

```text
error: balance has private access in Account
```

Det är poängen med att vara privat. Mer om det i [Inkapsling](../encapsulation.md).

## Slutsats

Vad har vi lärt oss? Börja med `private`. Öppna upp först när någon faktiskt behöver komma in.
