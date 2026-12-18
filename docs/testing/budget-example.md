---
title: Budgetexempel
author: Marcus Ackre Medina
parent: Testa din kod
nav_order: 14
---
# Budgetexempel

Vart tog pengarna vägen? Vi bygger något som kan svara, och vi skriver testerna först.

Vi ska nu utforska hur du kan använda TDD-metodiken för att skapa en budgetapplikation som hjälper användare att hålla koll på sina inkomster och utgifter per månad. Vi kommer att gå igenom processen steg för steg, börjande med att skapa pseudoklasser med tomma metoder, sedan skriva testerna för att säkerställa att allt fungerar som förväntat, och till sist implementera funktionaliteten för applikationen.

### Pseudoklasser med tomma metoder

Först börjar vi med att skapa pseudoklasser som representerar `Income` (inkomst) och `Expense` (utgift). Inkomster och utgifter är små, oföränderliga värden, och då passar `record` (en typ per fil: `Income.java` och `Expense.java`). Pengar lagrar vi som `BigDecimal` och inte som `double`: `double` räknar binärt och kan inte lagra till exempel 0,1 exakt, medan `BigDecimal` räknar decimalt.

```java
import java.math.BigDecimal;
import java.time.LocalDate;

public record Income(BigDecimal amount, String description, LocalDate date) { }
```

```java
import java.math.BigDecimal;
import java.time.LocalDate;

public record Expense(BigDecimal amount, String description, LocalDate date) { }
```

Själva budgeten (`BudgetBook.java`) får tomma metoder. De kompilerar, men kastar `UnsupportedOperationException` så att inget testar grönt av misstag:

```java
import java.math.BigDecimal;

public class BudgetBook {
    public void addIncome(Income income) { throw new UnsupportedOperationException(); }
    public void addExpense(Expense expense) { throw new UnsupportedOperationException(); }
    public BigDecimal getTotalIncome() { throw new UnsupportedOperationException(); }
    public BigDecimal getTotalExpense() { throw new UnsupportedOperationException(); }
    public BigDecimal getBalance() { throw new UnsupportedOperationException(); }
    public String print() { throw new UnsupportedOperationException(); }
}
```

### Testfall för Budgetapplikationen

Nu när vi har våra pseudoklasser, ska vi skriva testfall för att säkerställa att våra framtida implementationer fungerar som förväntat. Vi använder JUnit 5 (se [Fler exempel](more-examples.md) för beroendet i `pom.xml`). Metoden märkt `@BeforeEach` körs före varje test och lägger in en startinsättning, så varje test börjar från samma läge.

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

import java.math.BigDecimal;
import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.*;

public class BudgetBookTest {
    private BudgetBook budget;

    @BeforeEach
    void setUp() {
        budget = new BudgetBook();
        budget.addIncome(new Income(new BigDecimal("1000.00"), "Startdeposition", LocalDate.of(2021, 1, 1)));
    }

    @Test
    void addIncomeAddsToTotalIncome() {
        budget.addIncome(new Income(new BigDecimal("100.00"), "Swish", LocalDate.of(2021, 1, 1)));

        assertEquals(new BigDecimal("1100.00"), budget.getTotalIncome());
    }

    @Test
    void addExpenseAddsToTotalExpense() {
        budget.addExpense(new Expense(new BigDecimal("100.00"), "Mat", LocalDate.of(2021, 1, 2)));

        assertEquals(new BigDecimal("100.00"), budget.getTotalExpense());
    }

    @Test
    void balanceIsIncomeMinusExpense() {
        budget.addExpense(new Expense(new BigDecimal("100.00"), "Mat", LocalDate.of(2021, 1, 2)));
        budget.addExpense(new Expense(new BigDecimal("250.00"), "Kaffe (ja, så mycket)", LocalDate.of(2021, 1, 3)));

        assertEquals(new BigDecimal("650.00"), budget.getBalance());
    }

    @Test
    void printShowsTotalsAndBalance() {
        budget.addExpense(new Expense(new BigDecimal("100.00"), "Mat", LocalDate.of(2021, 1, 2)));

        String expected = "Inkomster: 1000.00\nUtgifter: 100.00\nSaldo: 900.00";
        assertEquals(expected, budget.print());
    }

    @ParameterizedTest
    @ValueSource(strings = {"0", "-50"})
    void addExpenseZeroOrNegativeAmountThrows(String amount) {
        Expense expense = new Expense(new BigDecimal(amount), "Fel", LocalDate.of(2021, 1, 2));

        assertThrows(IllegalArgumentException.class, () -> budget.addExpense(expense));
    }
}
```

Observera att `assertEquals` på `BigDecimal` jämför även antalet decimaler: `1100.00` och `1100` är inte lika. Därför skriver vi alla belopp med två decimaler.

Kör testerna mot skelettet:

```text
Tests run: 6, Failures: 0, Errors: 6, Skipped: 0
```

Allt är rött, och inte ens startinsättningen i `setUp` går igenom. Det är precis rätt läge att börja från.

### Implementering av Budgetapplikationen

Nu är det dags att implementera funktionaliteten för vår Budgetapplikation med hjälp av TDD-metoden. Vi ersätter de tomma metoderna i `BudgetBook` så att testerna blir gröna:

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class BudgetBook {
    private final List<Income> incomes = new ArrayList<>();
    private final List<Expense> expenses = new ArrayList<>();

    public void addIncome(Income income) {
        requirePositive(income.amount());
        incomes.add(income);
    }

    public void addExpense(Expense expense) {
        requirePositive(expense.amount());
        expenses.add(expense);
    }

    public BigDecimal getTotalIncome() {
        return incomes.stream().map(Income::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public BigDecimal getTotalExpense() {
        return expenses.stream().map(Expense::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public BigDecimal getBalance() {
        return getTotalIncome().subtract(getTotalExpense());
    }

    public String print() {
        return String.join("\n",
                "Inkomster: " + format(getTotalIncome()),
                "Utgifter: " + format(getTotalExpense()),
                "Saldo: " + format(getBalance()));
    }

    private static void requirePositive(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Beloppet måste vara större än noll: " + amount);
        }
    }

    private static String format(BigDecimal amount) {
        return String.format(Locale.ROOT, "%.2f", amount);
    }
}
```

```text
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
```

Notera `Locale.ROOT`. Utan den skulle utskriften bli `1000,00` på en dator med svenska inställningar och `1000.00` på en med engelska, och testet skulle vara rött på någons maskin. Ett test som beror på vem som kör det är ett flaky test.

### Avslutning

Grattis! Nu har du skapat en Budgetapplikation genom Test-driven Development i Java. Du började med
att skapa pseudoklasser med tomma metoder, skrev sedan testfall för att säkerställa funktionalitet,
och avslutade med att implementera applikationen. Test-driven Development är en kraftfull metodik
som hjälper dig att bygga robusta och pålitliga applikationer.

Fortsätt att öva och experimentera med TDD-metoden och Java-programmering för att förbättra dina
färdigheter och bli en ännu skickligare utvecklare!

### Obligatorisk dad joke:

Varför gillar programmerare att arbeta sent på kvällen? <br> För att kodningen är bättre när det är
nattklasser!
