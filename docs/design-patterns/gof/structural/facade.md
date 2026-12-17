---
title: Facade
description: "Ett subsystem har många steg som måste göras i rätt ordning. Att kräva att varje anropare kan alla steg är sköra och upprepande. Facade samlar dem."
parent: "Strukturmönster (Structural)"
nav_order: 50
---

# Facade

## Problemet

Ett subsystem (till exempel att spara till en databas: öppna anslutning, starta transaktion, köra fråga, hantera fel, committa, stänga anslutning) har många steg som måste göras i rätt ordning. Att kräva att varje anropare känner till alla steg är skört och upprepande.

## Lösningen

```java
// Det komplexa subsystemet: flera klasser, flera steg
class DatabaseConnection {
    public void open() { System.out.println("Ansluter..."); }
    public void close() { System.out.println("Stänger..."); }
}

class TransactionManager {
    public void begin() { System.out.println("Startar transaktion..."); }
    public void commit() { System.out.println("Committar..."); }
    public void rollback() { System.out.println("Rullar tillbaka..."); }
}

class QueryExecutor {
    public void execute(String sql) { System.out.println("Kör: " + sql); }
}

// Facade: döljer alla stegen bakom en enda metod
class DatabaseFacade {
    private final DatabaseConnection connection = new DatabaseConnection();
    private final TransactionManager transaction = new TransactionManager();
    private final QueryExecutor executor = new QueryExecutor();

    public void saveCustomer(String sql) {
        connection.open();
        try {
            transaction.begin();
            executor.execute(sql);
            transaction.commit();
        } catch (RuntimeException e) {
            transaction.rollback();
            throw e;
        } finally {
            connection.close();
        }
    }
}
```

```java
var db = new DatabaseFacade();
db.saveCustomer("INSERT INTO Customers ...");   // Anroparen ser bara ETT anrop
```

Du har sett samma idé i ett [repository](../../repository-dependency-inversion.md), som gömmer lagringens detaljer bakom ett litet interface, och i [Unit of Work](../../unit-of-work.md), som samlar flera ändringar i en transaktion.

En knapp på kaffeautomaten, och bakom luckan händer femton saker som du slipper.

## TL;DR

Facade samlar interaktionen med ett komplext subsystem bakom ett litet, enkelt gränssnitt. Subsystemets komplexitet finns kvar, men bara facaden behöver känna till den.
