---
title: Repository och Dependency Inversion
description: "Problemet: kod som pratar direkt med databasen (eller en fil) blandar affärslogik med detaljer om var datan ligger. Repository göm undan datakällan."
parent: Designmönster
nav_order: 20
---

# Repository och Dependency Inversion

## När du läst detta ska du kunna

- Förklara vad Repository-mönstret gömmer undan
- Förklara Dependency Inversion-principen, och skillnaden mot dependency injection

## Repository — göm undan datakällan

Problemet: kod som pratar direkt med databasen (JDBC, [JPA](../orm/index.md), SQL eller en fil) blandar affärslogik med detaljer om *var* datan råkar ligga. Byter du datakälla, eller vill testa utan en riktig databas, sitter du fast.

```java
record Customer(int id, String name) { }

interface CustomerRepository {
    Optional<Customer> findById(int id);
    void add(Customer customer);
}

// En fake som håller kunderna i en vanlig Map: ingen databas krävs
class InMemoryCustomerRepository implements CustomerRepository {
    private final Map<Integer, Customer> customers = new HashMap<>();

    @Override
    public Optional<Customer> findById(int id) { return Optional.ofNullable(customers.get(id)); }

    @Override
    public void add(Customer customer) { customers.put(customer.id(), customer); }
}
```

Resten av applikationen pratar bara med `CustomerRepository`. Vid test använder du `InMemoryCustomerRepository`, ingen databas krävs. En version som sparar i en riktig databas implementerar samma interface (hur JDBC-anrop och transaktioner ser ut visar [Unit of Work](unit-of-work.md)), men någon sådan version har jag inte byggt här. Hur du vet att en fake och en riktig lagring beter sig lika visar [Kontraktstester för repositories](repository-contract-tests.md).

## Dependency Inversion — principen bakom

Det här är "D" i [SOLID](solid/isp-dip.md), och det är en **princip**, inte kod: *högnivåkod ska bero på abstraktioner (interfaces), inte på konkreta lågnivådetaljer.*

```java
// Fel väg: OrderService beror direkt på en konkret klass
class TightOrderService {
    private final InMemoryCustomerRepository repo = new InMemoryCustomerRepository();
}

// Rätt väg: OrderService beror på ett interface
class OrderService {
    private final CustomerRepository repo;

    OrderService(CustomerRepository repo) { this.repo = repo; }

    String customerName(int id) {
        return repo.findById(id).map(Customer::name).orElse("okänd kund");
    }
}
```

Skillnaden är subtil men avgörande: `OrderService` vet fortfarande inte, och bryr sig inte om, huruvida kunderna kommer från en databas, en fil eller ett minneslager. Beroendet pekar mot abstraktionen, och därav namnet: principen "vänder om" det naturliga beroendet mot en konkret implementation.

## Dependency Inversion vs Dependency Injection — inte samma sak

De här två termerna blandas ofta ihop, men de svarar på olika frågor:

| | Vad det är | Frågan den svarar på |
|---|---|---|
| **Dependency Inversion** | En designprincip | *Vem ska en klass bero på, konkreta klasser eller interfaces?* |
| **Dependency Injection** | En teknik | *Hur får klassen tag i den instans den behöver?* |

`OrderService`-exemplet ovan följer Dependency Inversion: konstruktorn tar ett interface. Men *någon* måste fortfarande skapa och skicka in den konkreta instansen:

```java
var repo = new InMemoryCustomerRepository();
repo.add(new Customer(1, "Kalle"));

var service = new OrderService(repo);   // Här sker injektionen, för hand
System.out.println(service.customerName(1));   // Kalle
System.out.println(service.customerName(2));   // okänd kund
```

Det steget, att koppla ihop interfacet med en konkret implementation, ofta automatiskt via en container, är Dependency Injection. Se [Composition root](composition-root.md) för var objekten sätts ihop, och [Spring Boot](../web/index.md) för hur det görs i ett ramverk.

Tänk vägguttag: lampan bryr sig inte om var strömmen kommer ifrån, bara att kontakten passar.

## TL;DR

Repository gömmer datakällan bakom ett interface, så affärslogik slipper bry sig om SQL, JPA eller filer. Dependency Inversion är principen att bero på interfaces i stället för konkreta klasser. Dependency Injection är den separata tekniken som faktiskt förser klassen med en instans att använda.
