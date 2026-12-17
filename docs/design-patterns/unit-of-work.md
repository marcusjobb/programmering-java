---
title: Unit of Work
description: "Ett köp ändrar flera saker. Unit of Work samlar ändringarna och genomför dem tillsammans, eller inte alls. I en databas heter det transaktion."
parent: Designmönster
nav_order: 24
---

# Unit of Work

## När du läst detta ska du kunna

- Förklara varför en halv ändring är värre än ingen ändring
- Förklara hur ett Unit of Work samlar ändringar och genomför dem tillsammans
- Skriva en transaktion med JDBC (`setAutoCommit(false)`, `commit`, `rollback`)
- Avgöra när ett eget repository-lager bara är ett extra lager

## En halv ändring

En kund köper en piratanka och en sällsynt tomteanka i webbshopen för begagnade gummiankor. Det finns bara en tomteanka. Vad ska hända?

Utan Unit of Work går ändringarna igenom en i taget. Piratankan försvinner ur lagret, tomteankan kraschar, och ordern sparas aldrig. Kunden får ingenting, men lagret har tappat en anka. Det är en **halv ändring**, och de är värst.

Typerna är små, och var och en ligger i sin fil. Produkten är ett värde, ordern är en entitet och därför en `class`:

**`Product.java`**

```java
public record Product(String name) { }
```

**`Order.java`**

```java
import java.util.UUID;

public class Order {
    private final UUID id = UUID.randomUUID();
    private final int total;

    public Order(int total) {
        this.total = total;
    }

    public UUID getId() {
        return id;
    }

    public int getTotal() {
        return total;
    }
}
```

Två lagringar. Ordrarna sparas i en lista, och lagret håller koll på hur många som finns:

**`OrderRepository.java`**

```java
import java.util.ArrayList;
import java.util.List;

public final class OrderRepository {
    private final List<Order> orders = new ArrayList<>();

    public void add(Order order) {
        orders.add(order);
    }

    public List<Order> all() {
        return List.copyOf(orders);
    }
}
```

**`StockRepository.java`**

```java
import java.util.Map;

public final class StockRepository {
    private final Map<Product, Integer> stock;

    public StockRepository(Map<Product, Integer> stock) {
        this.stock = stock;
    }

    public int available(Product product) {
        return stock.getOrDefault(product, 0);
    }

    public void remove(Product product, int quantity) {
        if (available(product) < quantity) {
            throw new IllegalStateException("Det finns inte nog av " + product.name() + ".");
        }
        stock.put(product, available(product) - quantity);
    }
}
```

`remove` ändrar direkt. Anropar du den två gånger och den andra kastar, är den första ändringen redan gjord:

```java
var pirate = new Product("Piratanka");
var santa = new Product("Tomteanka (sällsynt)");
var orders = new OrderRepository();
Map<Product, Integer> start = new HashMap<>();
start.put(pirate, 2);
start.put(santa, 1);
var stock = new StockRepository(start);

try {
    stock.remove(pirate, 1);   // går bra
    stock.remove(santa, 2);    // finns bara 1: kastar
    orders.add(new Order(1500));
} catch (IllegalStateException e) {
    // Kraschen sväljs här så att exemplet blir kort.
}

System.out.println(stock.available(pirate));   // 1, borde vara 2
```

En piratanka försvann för ett köp som aldrig blev av. (Record-typen `Product` fungerar som nyckel i en `Map`, eftersom ett record själv skapar `equals` och `hashCode` utifrån sina fält.)

## Lösningen: samla först, genomför sist

Ett **Unit of Work** (arbetsenhet) tar emot ändringarna utan att genomföra dem. Först vid `commit` kontrolleras allt, och först när allt är i ordning ändras något. De väntande försäljningarna får en egen liten typ:

**`Sale.java`**

```java
public record Sale(Product product, int quantity) { }
```

**`UnitOfWork.java`**

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

// Samlar ändringarna och genomför dem tillsammans, eller inte alls.
public final class UnitOfWork {
    private final OrderRepository orders;
    private final StockRepository stock;
    private final List<Order> pendingOrders = new ArrayList<>();
    private final List<Sale> pendingSales = new ArrayList<>();

    public UnitOfWork(OrderRepository orders, StockRepository stock) {
        this.orders = orders;
        this.stock = stock;
    }

    public void registerOrder(Order order) {
        pendingOrders.add(order);
    }

    public void registerSale(Product product, int quantity) {
        pendingSales.add(new Sale(product, quantity));
    }

    public void commit() {
        // Kontrollera allt först. Går något fel ska ingenting ha ändrats.
        Map<Product, Integer> wanted = new LinkedHashMap<>();
        for (Sale sale : pendingSales) {
            wanted.merge(sale.product(), sale.quantity(), Integer::sum);
        }
        wanted.forEach((product, quantity) -> {
            if (stock.available(product) < quantity) {
                throw new IllegalStateException("Det finns inte nog av " + product.name() + ".");
            }
        });

        pendingSales.forEach(sale -> stock.remove(sale.product(), sale.quantity()));
        pendingOrders.forEach(orders::add);

        rollback();
    }

    public void rollback() {
        pendingOrders.clear();
        pendingSales.clear();
    }
}
```

Läs `commit` uppifrån. Först kontrolleras **allt**. Det är först när inget kan gå fel som något ändras. `rollback` kastar bara bort det som väntade.

Testet som visar poängen:

```java
@Test
void commit_notEnoughStock_changesNothingAtAll() {
    unitOfWork.registerOrder(new Order(1500));
    unitOfWork.registerSale(PIRATE, 1);   // finns
    unitOfWork.registerSale(SANTA, 2);    // finns bara 1

    assertThrows(IllegalStateException.class, () -> unitOfWork.commit());

    assertTrue(orders.all().isEmpty());
    assertEquals(3, stock.available(PIRATE));   // inte ens den första försäljningen genomfördes
}
```

Här är `PIRATE` och `SANTA` statiska fält i testklassen (lagret börjar med tre piratankor och en tomteanka), och `orders`, `stock` och `unitOfWork` skapas i en `@BeforeEach`-metod.

Det här är en förenklad version, och en ärlig begränsning: `commit` kontrollerar först och ändrar sedan, men den är inte en riktig transaktion. Kraschar programmet *mitt* i ändringarna finns ingen återställning. Det löser en databas på riktigt, och det är dags att se hur.

## På riktigt: en transaktion i databasen

I en databas heter ett Unit of Work **transaktion**. Du säger åt databasen att vänta med att göra ändringarna permanenta, gör dem, och bestämmer sist: `commit` (behåll alla) eller `rollback` (släng alla). I JDBC gör du det på `Connection`:

- `setAutoCommit(false)` startar en transaktion. Utan det är varje enskilt SQL-kommando sin egen transaktion, alltså exakt den halva ändringen vi vill undvika.
- `commit()` gör alla ändringar permanenta.
- `rollback()` ångrar alla ändringar sedan transaktionen startade.

Exemplet kör mot SQLite i minnet, samma databas som i [Testa mot en databas med SQLite i minnet](../testing/testing-with-sqlite.md). Metoden som genomför köpet:

**`JdbcShop.java`** (utdrag, hela klassen finns längst ned)

```java
// Ett köp är en enhet: allt eller inget.
public void placeOrder(Map<String, Integer> items, int total) throws SQLException {
    connection.setAutoCommit(false);
    try {
        for (var item : items.entrySet()) {
            try (PreparedStatement update = connection.prepareStatement(
                    "UPDATE stock SET quantity = quantity - ? WHERE product = ? AND quantity >= ?")) {
                update.setInt(1, item.getValue());
                update.setString(2, item.getKey());
                update.setInt(3, item.getValue());
                if (update.executeUpdate() == 0) {
                    throw new IllegalStateException("Det finns inte nog av " + item.getKey() + ".");
                }
            }
        }
        try (PreparedStatement insert = connection.prepareStatement("INSERT INTO orders VALUES (?, ?)")) {
            insert.setString(1, UUID.randomUUID().toString());
            insert.setInt(2, total);
            insert.executeUpdate();
        }
        connection.commit();
    } catch (SQLException | RuntimeException e) {
        connection.rollback();
        throw e;
    } finally {
        connection.setAutoCommit(true);
    }
}
```

Läs den som `commit` ovan. `UPDATE ... AND quantity >= ?` ändrar bara raden om det finns nog, och `executeUpdate()` svarar med hur många rader som ändrades. Noll rader betyder att lagret inte räckte. Då kastar vi, och `catch`-blocket kör `rollback()`: piratankan som redan ändrats i den här transaktionen återställs. `finally` sätter tillbaka `autoCommit`, så att nästa användare av anslutningen inte ärver en öppen transaktion.

Kör vi samma köp som i exemplet ovan (en piratanka och två tomteankor, när det finns två respektive en):

```java
shop.placeOrder(items, 1500);   // items: Piratanka 1, Tomteanka 2
```

```text
Fel: Det finns inte nog av Tomteanka (sällsynt).
Piratankor kvar: 2
Ordrar: 0
Efter ett lyckat köp: 1 kvar, 1 order
```

Piratankorna är kvar, två stycken, trots att den första uppdateringen redan hade körts. Det är skillnaden mot den halva ändringen i början, och den här gången är det databasen som ser till att det håller, även om programmet skulle krascha mitt i.

**`JdbcShop.java`** (hela klassen)

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Map;
import java.util.UUID;

public final class JdbcShop {
    private final Connection connection;

    public JdbcShop(Connection connection) {
        this.connection = connection;
    }

    public void createSchema() throws SQLException {
        try (Statement statement = connection.createStatement()) {
            statement.execute("CREATE TABLE stock (product TEXT PRIMARY KEY, quantity INTEGER NOT NULL)");
            statement.execute("CREATE TABLE orders (id TEXT PRIMARY KEY, total INTEGER NOT NULL)");
        }
    }

    public void addStock(String product, int quantity) throws SQLException {
        try (PreparedStatement statement = connection.prepareStatement("INSERT INTO stock VALUES (?, ?)")) {
            statement.setString(1, product);
            statement.setInt(2, quantity);
            statement.executeUpdate();
        }
    }

    public int available(String product) throws SQLException {
        try (PreparedStatement statement = connection.prepareStatement("SELECT quantity FROM stock WHERE product = ?")) {
            statement.setString(1, product);
            try (var rows = statement.executeQuery()) {
                return rows.next() ? rows.getInt(1) : 0;
            }
        }
    }

    public int orderCount() throws SQLException {
        try (Statement statement = connection.createStatement();
             var rows = statement.executeQuery("SELECT COUNT(*) FROM orders")) {
            rows.next();
            return rows.getInt(1);
        }
    }

    // Ett köp är en enhet: allt eller inget.
    public void placeOrder(Map<String, Integer> items, int total) throws SQLException {
        connection.setAutoCommit(false);
        try {
            for (var item : items.entrySet()) {
                try (PreparedStatement update = connection.prepareStatement(
                        "UPDATE stock SET quantity = quantity - ? WHERE product = ? AND quantity >= ?")) {
                    update.setInt(1, item.getValue());
                    update.setString(2, item.getKey());
                    update.setInt(3, item.getValue());
                    if (update.executeUpdate() == 0) {
                        throw new IllegalStateException("Det finns inte nog av " + item.getKey() + ".");
                    }
                }
            }
            try (PreparedStatement insert = connection.prepareStatement("INSERT INTO orders VALUES (?, ?)")) {
                insert.setString(1, UUID.randomUUID().toString());
                insert.setInt(2, total);
                insert.executeUpdate();
            }
            connection.commit();
        } catch (SQLException | RuntimeException e) {
            connection.rollback();
            throw e;
        } finally {
            connection.setAutoCommit(true);
        }
    }
}
```

Och programmet som kör det, med anslutningen skapad i `main`:

**`JdbcDemo.java`**

```java
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.LinkedHashMap;
import java.util.Map;

public class JdbcDemo {
    public static void main(String[] args) throws SQLException {
        try (var connection = DriverManager.getConnection("jdbc:sqlite::memory:")) {
            var shop = new JdbcShop(connection);
            shop.createSchema();
            shop.addStock("Piratanka", 2);
            shop.addStock("Tomteanka (sällsynt)", 1);

            Map<String, Integer> items = new LinkedHashMap<>();
            items.put("Piratanka", 1);
            items.put("Tomteanka (sällsynt)", 2);

            try {
                shop.placeOrder(items, 1500);
            } catch (IllegalStateException e) {
                System.out.println("Fel: " + e.getMessage());
            }
            System.out.println("Piratankor kvar: " + shop.available("Piratanka"));
            System.out.println("Ordrar: " + shop.orderCount());

            shop.placeOrder(Map.of("Piratanka", 1), 750);
            System.out.println("Efter ett lyckat köp: " + shop.available("Piratanka") + " kvar, " + shop.orderCount() + " order");
        }
    }
}
```

Programmet behöver drivrutinen `org.xerial:sqlite-jdbc` i klassvägen (i Maven ett beroende med `runtime`-scope). Vi har kört det med version 3.55.0.0.

## Du har redan både Repository och Unit of Work i JPA

I [JPA](../orm/index.md) är `EntityManager` ett Unit of Work: du anropar `persist` och ändrar objekt, och ändringarna skrivs till databasen i en transaktion när den genomförs. Du bygger alltså inte det här själv i en riktig app. Syftet med den lilla versionen och med JDBC-exemplet är att du ska förstå *vad* de gör. Eftersom JPA-avsnittet i boken ännu inte är skrivet har jag inte kört något JPA-exempel här (ej kontrollerat), så jämförelsen bygger på hur JPA brukar beskrivas, inte på kod från den här boken.

Det leder till en fråga som delar Java-världen: behövs ett eget repository ovanpå JPA eller Spring Data?

| Läge | Eget repository? |
|---|---|
| Du vill byta lagring, eller ha en enkel fake i testerna | Ja, det är precis vad det är till för. |
| Du använder JPA och bara vill hämta och spara | Troligen onödigt. `EntityManager` kan redan det, och ett generiskt `Repository<T>` ovanpå ger ett lager som mest vidarebefordrar anrop. |
| Du har riktiga frågor i domänspråket (`ordersForCustomer`, `unpaidOlderThan(days)`) | Ja, ett *specifikt* repository med metoder som beskriver affären, inte en generell `findAll().stream().filter(...)`. |
| Du skickar ut en öppen databasfråga eller en lat lista ur repositoryt | Var försiktig. Då läcker databasen ut igen, och testerna beror på hur ramverket översätter frågorna. |

Tumregel: skriv ett repository när du har ett skäl (byta lagring, isolera i test, domänfrågor). "Alla gör så" är inget skäl. Ett vanligt mönster på arbetsplatser är tre lager som bara skickar vidare: en controller som anropar en service som anropar ett repository som anropar databasen, och ingen av dem gör något. Fråga alltid vad lagret *lägger till*. Är svaret "ingenting, men det är så vi gör", ta bort det.

Grunderna för Repository finns på [Repository och Dependency Inversion](repository-dependency-inversion.md), och på [Kontraktstester för repositories](repository-contract-tests.md) ser du hur du vet att två lagringar är utbytbara.

## Prova själv

`UnitOfWork.commit` kontrollerar lagret först. Vad händer om två `registerSale` gäller samma produkt (`PIRATE`, 2 st vardera) och lagret har 3? Gå igenom raden med `merge` och förklara.

<details>
<summary>Lösningsförslag</summary>

`merge` summerar försäljningarna per produkt innan lagret kontrolleras. Två gånger två är fyra, lagret har tre, så `commit` kastar. Utan summeringen hade varje försäljning för sig (2 av 3) sett ut att gå bra, och den andra hade kraschat först efter att den första redan ändrat lagret. Det är en halv ändring igen.

</details>

## TL;DR

Ett Unit of Work samlar ändringar och genomför dem tillsammans, eller inte alls, så att du slipper halva ändringar. I en databas heter det transaktion: `setAutoCommit(false)`, `commit`, och `rollback` när något går fel. Skriv ett eget lager bara när du har ett skäl, och fråga alltid vad lagret tillför.
