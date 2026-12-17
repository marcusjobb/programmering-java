---
title: Kontraktstester för repositories
description: "Att två klasser implementerar samma interface visar bara att signaturerna stämmer. Ett kontraktstest körs mot varje lagring och visar att de beter sig lika."
parent: Designmönster
nav_order: 22
---

# Kontraktstester för repositories

## När du läst detta ska du kunna

- Förklara varför ett interface inte räcker för att två lagringar ska vara utbytbara
- Skriva kontrakttester en gång och köra dem mot flera implementationer
- Se hur en implementation som fuskar åker dit

## Problemet

Webbshopen för begagnade gummiankor sparar ordrar. Idag i minnet, imorgon i en fil, nästa vecka i en databas. Hur vet vi att bytet inte förstör något?

Att två klasser implementerar samma interface betyder bara att *signaturerna* stämmer. Det säger inget om att de *beter sig* likadant. Svaret är ett **kontraktstest**: kontrollerna skrivs en gång mot interfacet, och körs sedan mot varje lagring. Lagringen får vara hur ful som helst inuti, men den måste hålla kontraktet.

Grunden för Repository står på [Repository och Dependency Inversion](repository-dependency-inversion.md). Idén med ett kontrakt som ett test kontrollerar kommer från [LSP](solid/ocp-lsp.md#lsp-kontraktet-är-mer-än-signaturen).

## Kontraktet

Ordern är en entitet, alltså en `class`:

**`Order.java`**

```java
import java.util.UUID;

public class Order {
    private final UUID id;
    private final int total;

    public Order(int total) {
        this(UUID.randomUUID(), total);
    }

    public Order(UUID id, int total) {
        this.id = id;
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

Det här är allt resten av programmet får veta om lagringen:

**`OrderRepository.java`**

```java
import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface OrderRepository {
    void add(Order order);
    List<Order> all();
    Optional<Order> find(UUID id);
}
```

Inget i kontraktet nämner filer, listor eller databaser. Det är poängen.

## Två lagringar

Första lagringen är en lista i minnet. Snabb, enkel och bra i tester:

**`InMemoryOrderRepository.java`**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

public final class InMemoryOrderRepository implements OrderRepository {
    private final List<Order> orders = new ArrayList<>();

    @Override
    public void add(Order order) {
        orders.add(order);
    }

    @Override
    public List<Order> all() {
        return List.copyOf(orders);
    }

    @Override
    public Optional<Order> find(UUID id) {
        return orders.stream().filter(order -> order.getId().equals(id)).findFirst();
    }
}
```

Andra lagringen är en textfil, en rad per order (`id;total`). Samma kontrakt, helt annan insida. I C#-boken är det en JSON-fil, men Java har inget JSON i standardbiblioteket, och ett bibliotek hade gjort exemplet längre utan att göra poängen tydligare.

**`FileOrderRepository.java`**

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

public final class FileOrderRepository implements OrderRepository {
    private final Path path;

    public FileOrderRepository(Path path) {
        this.path = path;
    }

    @Override
    public void add(Order order) {
        try {
            Files.writeString(path, order.getId() + ";" + order.getTotal() + System.lineSeparator(),
                    StandardOpenOption.CREATE, StandardOpenOption.APPEND);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    @Override
    public List<Order> all() {
        if (!Files.exists(path)) {
            return List.of();
        }
        try {
            return Files.readAllLines(path).stream()
                    .map(line -> line.split(";"))
                    .map(parts -> new Order(UUID.fromString(parts[0]), Integer.parseInt(parts[1])))
                    .toList();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    @Override
    public Optional<Order> find(UUID id) {
        return all().stream().filter(order -> order.getId().equals(id)).findFirst();
    }
}
```

`all()` läser filen varje gång, och `find` går igenom alla rader. Det är långsamt i en riktig butik, men det räcker för att visa idén. Att `IOException` blir ett `UncheckedIOException` beror på att interfacet inte deklarerar några kontrollerade undantag. Ett `throws IOException` hade avslöjat *hur* lagringen fungerar, och det ska inte stå i kontraktet.

## Kontraktstesterna

Testerna skrivs i en abstrakt basklass. Den vet inte vilken lagring den testar, bara hur man *skaffar* en. JUnit 5 hittar `@Test`-metoderna i basklassen och kör dem i varje subklass:

**`OrderRepositoryContract.java`**

```java
import java.util.List;
import java.util.Optional;
import java.util.UUID;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

public abstract class OrderRepositoryContract {
    protected abstract OrderRepository createRepository();

    @Test
    void all_freshRepository_isEmpty() {
        assertTrue(createRepository().all().isEmpty());
    }

    @Test
    void add_thenFind_returnsTheSameOrder() {
        OrderRepository repository = createRepository();
        var order = new Order(1200);

        repository.add(order);
        Optional<Order> found = repository.find(order.getId());

        assertTrue(found.isPresent());
        assertEquals(order.getId(), found.get().getId());
        assertEquals(order.getTotal(), found.get().getTotal());
    }

    @Test
    void find_unknownId_returnsEmpty() {
        assertTrue(createRepository().find(UUID.randomUUID()).isEmpty());
    }

    @Test
    void all_keepsTheOrderTheOrdersWereAdded() {
        OrderRepository repository = createRepository();
        var first = new Order(100);
        var second = new Order(200);

        repository.add(first);
        repository.add(second);

        assertEquals(List.of(first.getId(), second.getId()),
                repository.all().stream().map(Order::getId).toList());
    }
}
```

Och så en liten klass per lagring som bara säger *hur* ett repository skapas:

**`InMemoryOrderRepositoryTest.java`**

```java
public class InMemoryOrderRepositoryTest extends OrderRepositoryContract {
    @Override
    protected OrderRepository createRepository() {
        return new InMemoryOrderRepository();
    }
}
```

**`FileOrderRepositoryTest.java`**

```java
import java.nio.file.Path;
import org.junit.jupiter.api.io.TempDir;

public class FileOrderRepositoryTest extends OrderRepositoryContract {
    @TempDir
    Path tempDir;

    @Override
    protected OrderRepository createRepository() {
        return new FileOrderRepository(tempDir.resolve("orders.txt"));
    }
}
```

`@TempDir` ger varje test en egen tom mapp och tar bort den efteråt, så du slipper skriva städkod själv. (Skulle du behöva städa något annat kan du låta testklassen ha en `@AfterEach`-metod.)

Kör `mvn test`. Samma fyra tester, två lagringar, åtta tester, alla gröna. Ordrarna sparas nu i en fil i stället för i minnet, och inte ett enda test behövde ändras. Det är vad ett repository lovar.

## Den som fuskar åker dit

Lägg till en tredje lagring som implementerar interfacet, men lämnar tillbaka ordrarna i omvänd ordning:

**`ReversedOrderRepository.java`**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

public final class ReversedOrderRepository implements OrderRepository {
    private final List<Order> orders = new ArrayList<>();

    @Override
    public void add(Order order) {
        orders.add(order);
    }

    @Override
    public List<Order> all() {
        return orders.reversed();
    }

    @Override
    public Optional<Order> find(UUID id) {
        return orders.stream().filter(order -> order.getId().equals(id)).findFirst();
    }
}
```

(`reversed()` finns på listor från och med Java 21.)

**`ReversedOrderRepositoryTest.java`**

```java
public class ReversedOrderRepositoryTest extends OrderRepositoryContract {
    @Override
    protected OrderRepository createRepository() {
        return new ReversedOrderRepository();
    }
}
```

Den kompilerar, eftersom signaturerna stämmer. Men `all_keepsTheOrderTheOrdersWereAdded` blir rött, och de tre andra är gröna:

```text
Tests run: 4, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in contract.ReversedOrderRepositoryTest
ReversedOrderRepositoryTest>OrderRepositoryContract.all_keepsTheOrderTheOrdersWereAdded:46
expected: <[a1cdb134-…, 8248773a-…]> but was: <[8248773a-…, a1cdb134-…]>
```

Du behövde inte skriva ett enda nytt test för att hitta felet.

## Fler lagringar utan fler tester

Lägger du till en fjärde variant, till exempel SQLite eller CSV, skriver du en klass på fem rader och får alla kontrollerna gratis. Klarar den dem är den en riktig `OrderRepository`.

Ett test som skriver till disk, som `FileOrderRepositoryTest`, är ett [integrationstest](../testing/integration-tests.md). Det är okej, men det hör hemma högre upp i [testpyramiden](../testing/test-pyramid.md) och tar längre tid än ett test mot lagringen i minnet. Vill du köra samma kontrakt mot en riktig databas finns ett sätt att göra det i [Testa mot en databas med SQLite i minnet](../testing/testing-with-sqlite.md).

## Håll kontraktet litet

Det är lockande att lägga till `findByCustomer`, `sort` och `export` i interfacet. Då tvingas alla varianter implementera allt, och du har återskapat en databas. En bokhylla behöver inte kunna laga mat. Har du riktiga frågor i domänspråket, skriv ett *specifikt* repository för dem. Se tabellen på [Unit of Work](unit-of-work.md#du-har-redan-både-repository-och-unit-of-work-i-jpa).

## Prova själv

Lägg till `find_afterAddingTwo_returnsTheRightOne` i kontraktet. Behöver du ändra någon av lagringarna?

<details>
<summary>Lösningsförslag</summary>

Nej. Testet läggs till en gång i `OrderRepositoryContract`, och körs direkt mot alla lagringar. Det är hela poängen.

</details>

## TL;DR

Ett interface lovar signaturer, inte beteende. Skriv kontrollerna en gång mot interfacet och kör dem mot varje implementation. Då kan lagringen bytas utan att något test ändras, och en implementation som fuskar åker dit direkt.
