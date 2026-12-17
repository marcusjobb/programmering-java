---
title: Testramverk och mock-bibliotek
description: "JUnit 5, TestNG och JUnit 4 jämförda sida vid sida, tre sätt att skriva assert, och Mockito i två stilar. Du behöver inte lära dig alla, bara känna igen dem."
parent: Testa din kod
nav_order: 57
---

# Testramverk och mock-bibliotek: en snabb jämförelse

På jobbet möter du olika verktyg beroende på vad teamet valde för några år sedan. Grundidén är densamma överallt: arrangera, agera, kontrollera. Det är bara namnen som skiljer. Den här boken använder **JUnit 5** och **Mockito**.

## TL;DR

- Tre testramverk du kan stöta på i Java: JUnit 5, TestNG och det äldre JUnit 4. Byt annoteringarna och `assert`-raderna, så är du över.
- Tre sätt att skriva kontrollen: JUnit:s egna `assertEquals`, **AssertJ** och **Hamcrest**.
- Mockito är det mock-bibliotek de flesta använder, och det går att skriva i två stilar.
- Går du in i ett befintligt projekt: använd det som redan finns.

Alla exempel på den här sidan är kompilerade och körda med JUnit 5.11.4, TestNG 7.10.2, JUnit 4.13.2, AssertJ 3.26.3, Hamcrest 3.0 och Mockito 5.14.2.

---

## Del 1: testramverk

| Det du gör | JUnit 5 | TestNG | JUnit 4 |
|---|---|---|---|
| markera ett test | `@Test` | `@Test` | `@Test` |
| paketet för `@Test` | `org.junit.jupiter.api` | `org.testng.annotations` | `org.junit` |
| test med flera värden | `@ParameterizedTest` + `@CsvSource` | `@Test(dataProvider = "...")` + `@DataProvider` | `@RunWith(Parameterized.class)` + `@Parameters` + konstruktor |
| köra något före varje test | `@BeforeEach` | `@BeforeMethod` | `@Before` |
| testklassen måste vara `public` | nej | nej | **ja** |
| kontrollera likhet | `assertEquals(förväntat, faktiskt)` | `assertEquals(faktiskt, förväntat)` | `assertEquals(förväntat, faktiskt)` |
| kontrollera att fel kastas | `assertThrows(X.class, () -> ...)` | `assertThrows(X.class, () -> ...)` | `assertThrows(X.class, () -> ...)` (från 4.13) |

Titta på raden om `assertEquals`. **TestNG har argumenten i omvänd ordning.** Skriver du `assertEquals(2, 3)` i TestNG blir felet `expected [3] but found [2]`: det andra argumentet är det förväntade. Det är den vanligaste fällan när du byter mellan ramverken, så var extra noga.

Och i JUnit 4 måste testklassen vara `public`. Annars säger JUnit `The class ... is not public` och inga tester körs. I JUnit 5 och TestNG fungerar klasser utan `public`.

Samma test i tre dialekter:

```java
// JUnit 5
class HelperTest {

    @Test
    void isOnNiceListFiveGoodDeedsReturnsTrue() {
        assertTrue(Helper.isOnNiceList(5));
    }
}

// TestNG
public class HelperTest {

    @Test
    public void isOnNiceListFiveGoodDeedsReturnsTrue() {
        assertTrue(Helper.isOnNiceList(5));
    }
}

// JUnit 4
public class HelperTest {

    @Test
    public void isOnNiceListFiveGoodDeedsReturnsTrue() {
        assertTrue(Helper.isOnNiceList(5));
    }
}
```

Det som skiljer är `import`-raderna högst upp, och `public` i de två sista. `Helper` är en liten klass med `isOnNiceList(int goodDeeds)` som returnerar `true` från fem goda gärningar.

Parametriserade tester ser olika ut i alla tre. Här samma test, med fyra och fem goda gärningar:

```java
// JUnit 5
@ParameterizedTest
@CsvSource({"4, false", "5, true"})
void isOnNiceListAroundTheLimit(int deeds, boolean expected) {
    assertEquals(expected, Helper.isOnNiceList(deeds));
}

// TestNG
@DataProvider(name = "deeds")
public Object[][] deeds() {
    return new Object[][] {{4, false}, {5, true}};
}

@Test(dataProvider = "deeds")
public void isOnNiceListAroundTheLimit(int deeds, boolean expected) {
    assertEquals(Helper.isOnNiceList(deeds), expected);
}

// JUnit 4: hela klassen körs en gång per rad
@RunWith(Parameterized.class)
public class HelperTest {

    @Parameterized.Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {{4, false}, {5, true}});
    }

    private final int deeds;
    private final boolean expected;

    public HelperTest(int deeds, boolean expected) {
        this.deeds = deeds;
        this.expected = expected;
    }

    @Test
    public void isOnNiceListAroundTheLimit() {
        assertEquals(expected, Helper.isOnNiceList(deeds));
    }
}
```

Det är här JUnit 5 är tydligast: en annotering och data på raden över. JUnit 4 kräver att hela klassen byggs om, och alla andra tester i klassen körs också en gång per rad.

**Vilket ska du välja?** För ett nytt projekt är JUnit 5 ett vanligt val. Kan du ett av dem är steget till de andra litet. Går du in i ett befintligt projekt: använd det som redan finns. Ett team med tre testramverk blandat är värre än vilket som helst av dem. Jämförelsen på den här sidan provkördes med TestNG och JUnit 4 i varsitt projekt, utan att blanda dem med JUnit 5.

## Del 2: tre sätt att skriva kontrollen

Själva testramverket kommer med `assertEquals` och några till. Många team lägger till ett bibliotek för att få läsbarare kontroller och bättre felmeddelanden.

| Det du gör | JUnit 5 | AssertJ | Hamcrest |
|---|---|---|---|
| kontrollera likhet | `assertEquals(26, age)` | `assertThat(age).isEqualTo(26)` | `assertThat(age, is(26))` |
| kontrollera `true` | `assertTrue(x)` | `assertThat(x).isTrue()` | `assertThat(x, is(true))` |
| kontrollera ett fel | `assertThrows(X.class, () -> ...)` | `assertThatThrownBy(() -> ...).isInstanceOf(X.class).hasMessage("...")` | (inget eget, använd testramverkets) |
| beroende | ingår i JUnit | `org.assertj:assertj-core` | `org.hamcrest:hamcrest` |

Samma test i alla tre:

```java
@Test
void junit() {
    assertTrue(Helper.isOnNiceList(5));
}

@Test
void assertJ() {
    org.assertj.core.api.Assertions.assertThat(Helper.isOnNiceList(5)).isTrue();
}

@Test
void hamcrest() {
    org.hamcrest.MatcherAssert.assertThat(Helper.isOnNiceList(5), is(true));
}
```

I ett riktigt projekt importerar du *en* `assertThat` med `import static`, så att du kan skriva bara `assertThat(...)`. I exemplet ovan står hela sökvägarna utskrivna, bara för att visa att AssertJ och Hamcrest båda heter `assertThat` och inte får importeras på samma gång.

Skillnaden syns när testet blir rött. Samma fel, `25` mot `26`, i de tre biblioteken:

```text
// JUnit 5
expected: <26> but was: <25>

// AssertJ
expected: 26
 but was: 25

// Hamcrest
Expected: is <26>
     but: was <25>
```

AssertJ läses från vänster till höger, och editorn föreslår metoderna när du skrivit punkten efter `assertThat(...)`. Det är därför många föredrar det. Hamcrest är äldre och används ofta tillsammans med JUnit 4. Det viktiga är att du känner igen dem när du ser dem.

## Del 3: Mockito i två stilar

Mockito är det mock-bibliotek de flesta använder i Java, och det går att skriva på två sätt. Det första är det som den här boken visar. Det andra heter **BDD-stilen** (Behaviour Driven Development) och byter ut orden så att testet läses som Given–When–Then:

| Det du gör | Klassisk stil | BDD-stil |
|---|---|---|
| skapa låtsas-objekt | `var c = mock(ChatClient.class);` | `var c = mock(ChatClient.class);` |
| bestämma svaret | `when(c.ask(anyString())).thenReturn("Ho ho ho!");` | `given(c.ask(anyString())).willReturn("Ho ho ho!");` |
| kontrollera att det anropades | `verify(c).ask("Hej");` | `then(c).should().ask("Hej");` |
| kontrollera att det inte anropades | `verify(c, never()).ask(anyString());` | `then(c).should(never()).ask(anyString());` |

BDD-stilen kommer från `org.mockito.BDDMockito`. Båda gör exakt samma sak. Det är en smaksak, och exemplen i boken använder den klassiska stilen för att den är kortare.

Så här ser ett helt test ut i BDD-stil:

```java
@Test
void bddMockito() {
    var client = mock(ChatClient.class);
    given(client.ask(anyString())).willReturn("Ho ho ho!");

    client.ask("Hej");

    then(client).should().ask("Hej");
}
```


## Så minns du det

| Ord du ser | Betyder |
|---|---|
| `@Test` | "det här är ett test" |
| `@ParameterizedTest`, `@DataProvider`, `@Parameters` | "kör samma test med flera värden" |
| `@BeforeEach`, `@BeforeMethod`, `@Before` | "kör det här före varje test" |
| `mock(T.class)`, `@Mock` | "gör ett låtsas-objekt av interfacet T" |
| `when...thenReturn`, `given...willReturn` | "säg vad låtsas-objektet ska svara" |
| `verify`, `then...should` | "kontrollera att det blev anropat" |
| `assertThat(...)` | "kontrollera med AssertJ eller Hamcrest" |

Ett mock-bibliotek bygger i första hand låtsas-objekt av **interface**. Därför gör du först koden testbar med ett interface, och mockar sedan. Se [Mockning med Mockito](mocking.md).
