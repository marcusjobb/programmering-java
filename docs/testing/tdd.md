---
title: TDD
author: Marcus Ackre Medina
description: "TDD vänder på ordningen: skriv testet innan du skriver koden. Det låter bakvänt, men det tvingar dig att tänka igenom vad metoden ska göra innan du skriver den."
parent: Testa din kod
nav_order: 10
---
# TDD

Nu ska vi vända upp och ner på allt du lärt dig hittils om programmering... Bokstavligt talat.

I denna artikel kommer vi att utforska TDD som ett kraftfullt programmeringsmönster som kan hjälpa dig skapa pålitliga och väl fungerande program. Istället för att skriva kod först och sedan testa den, tar vi en annan inriktning genom att först skriva testerna och sedan utveckla metoder som uppfyller testkraven. Låt oss fördjupa oss i vad TDD är och varför det är en så viktig del av modern programmering.

Du ska nu skriva metoder som anropar dina vanliga metoder i klassen, innan du implementerat din klass, och bestämma vilka inputs du vill skicka till klassen och vilka outputs du förväntar dig. Sen implementerar du metoden... weird va?

## TL;DR

Testdriven Utveckling (TDD) är ett programmeringsmönster där vi skriver testerna först innan vi implementerar metoder eller funktionalitet. Det hjälper oss att säkra programmets funktionalitet och överlevnad genom att låta testerna styra vår utvecklingsriktning. Med TDD kan vi känna oss trygga i att vårt program fungerar som förväntat och även underlättar vidare utveckling.

## När du läst detta ska du kunna

- Förstå konceptet bakom Testdriven Utveckling (TDD) och dess fördelar.
- Förklara hur TDD kan säkerställa att programmet fungerar korrekt.
- Identifiera skillnader mellan TDD och funktionsdriven utveckling.
- Förstå hur man implementerar TDD i sitt eget programmeringsarbete.
- Förstå fördelarna med att använda TDD för att skapa robusta och pålitliga program.

## Vad är Testdriven Utveckling (TDD)?

Testdriven Utveckling (TDD) är ett programmeringsmönster där vi först skriver tester innan vi skriver själva koden för att implementera den önskade funktionaliteten. Detta innebär att vi låter testerna styra vår utvecklingsprocess. Genom att först definiera testkraven kan vi säkerställa att vårt program fungerar korrekt innan vi går vidare till implementeringen. TDD hjälper oss att fokusera på att skriva enkla och väl strukturerade metoder som löser specifika problem.

## Fördelar med TDD

TDD erbjuder många fördelar för programmerare. Några av de viktigaste fördelarna inkluderar:

1. **Säkerhet och Robusthet**: Genom att skriva tester innan du skriver själva koden kan du säkerställa att ditt program fungerar korrekt och uppfyller kraven från början. Detta minskar risken för buggar och fel i koden.

2. **Bättre Kodkvalitet**: TDD främjar utveckling av välstrukturerad och lättläslig kod. Testerna fungerar som en slags dokumentation för hur koden ska användas och vilket beteende som förväntas.

3. **Förbättrad Utvecklingshastighet**: Trots att det kan verka som om TDD tar längre tid i början, hjälper det dig att undvika senare tidsspill på felsökning och buggfixning.

4. **Ökad Tillförlitlighet**: Med TDD kan du vara säker på att ditt program kommer att fungera korrekt, även när du gör ändringar eller lägger till ny funktionalitet.

## Skillnaden mellan TDD och Funktionsdriven Utveckling

I funktionsdriven utveckling följer vi traditionell programmeringsmetodik, där vi skriver koden först och sedan utvecklar tester för att kontrollera att koden fungerar som förväntat. Med TDD vänder vi på denna ordning genom att först skriva testerna och sedan skriva koden som uppfyller testfallen. På så sätt säkerställer vi att vår kod löser de problem som testerna har definierat.

## Hur man Implementerar TDD

Implementeringen av TDD kan delas in i följande steg:

1. **Skriv ett Test**: Definiera ett test som beskriver den funktionalitet du vill ha i ditt program.

2. **Kör Testet**: Kör testet och se till att det misslyckas eftersom den nödvändiga funktionaliteten ännu inte är implementerad.

3. **Skriv Koden**: Skriv den minimala koden som krävs för att passera testet.

4. **Kör Testet Igen**: Kör testet igen och se till att det nu passerar.

5. **Refaktorera Koden**: Förbättra koden om det behövs utan att ändra dess funktionalitet.

6. **Upprepa Processen**: Upprepa dessa steg för varje ny funktion eller ändring.

## Exempelkod - Testdriven Utveckling i Praktiken

Låt oss titta på ett enkelt exempel där vi implementerar en funktion som beräknar summan av två tal med hjälp av TDD:

```java
public class Calculator {
    public int add(int a, int b) {
        return 0;
    }
}
```

I TDD skulle vi först skriva testet för add-funktionen:

```java
public class CalculatorTest {
    @Test
    public void testAdd() {
        Calculator calculator = new Calculator();
        int result = calculator.add(2, 3);
        assertEquals(5, result);
    }
}
```

Eftersom vi ännu inte har implementerat add-funktionen, kommer testet att misslyckas. Sedan skriver vi koden för add-funktionen för att få testet att passera:

```java
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}
```

När vi kör testet igen, passerar det och vi kan vara säkra på att vår add-funktion fungerar som förväntat.

Det känns bakvänt att testa något som inte finns, eller hur? Efter några varv känns det bakvänt att låta bli.

## Slutsats

Testdriven Utveckling (TDD) är en kraftfull metod för att säkerställa att våra program fungerar korrekt och är robusta. Genom att skriva testerna först får vi en tydlig bild av hur vår kod ska fungera och vilket beteende som förväntas. Detta hjälper oss att skriva enkel och lättläslig kod som är lätt att underhålla och utveckla vidare. Nä alltså helt ärligt. Du kommer att skriva mindre kod när du vet att du enbart ska skapa kod som uppfyller specifika kriterier. Detta är en av de största fördelarna med TDD.

## Röd, grön, refaktorera

```mermaid
graph LR
    A[Röd: skriv test] --> B[Grön: implementera]
    B --> C[Refaktorera]
    C --> A
```

**Röd**: skriv ett test som misslyckas. Det ska misslyckas, du har ju inte implementerat något än.

**Grön**: skriv minsta möjliga kod som får testet att passera. Inga gissningar om framtida krav.

**Refaktorera**: förbättra strukturen utan att ändra beteendet. Testerna skyddar dig.

Nästa sida, [Röd Grön Blå](red-green-blue.md), tar samma varv med en blå fas där du städar.

## Fler tester: bygg upp täckning

Ett test räcker inte. Här är fler fall för `add`, och `@ParameterizedTest` låter dig köra samma test med olika indata utan att kopiera testkoden:

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculatorTest {
    @Test
    void add_twoNegativeNumbers_returnsCorrectSum() {
        assertEquals(-5, new Calculator().add(-2, -3));
    }

    @Test
    void add_zeroAndPositive_returnsSameNumber() {
        assertEquals(7, new Calculator().add(0, 7));
    }

    @ParameterizedTest
    @CsvSource({"2, 3, 5", "-1, 1, 0", "0, 0, 0"})
    void add_differentCombinations(int a, int b, int expected) {
        assertEquals(expected, new Calculator().add(a, b));
    }
}
```

## Struktur för ett test: Arrange, Act, Assert

```java
@Test
void nameForTest() {
    // Arrange: förbered allt som behövs
    var sut = new MyClass();
    int input = 5;

    // Act: kör det som testas
    int result = sut.myMethod(input);

    // Assert: kontrollera att resultatet är korrekt
    assertEquals(10, result);
}
```

## Testnamn

Namnge testerna så att de beskriver beteendet:

```
add_twoPositiveNumbers_returnsCorrectSum
divide_byZero_throwsArithmeticException
findById_unknownId_returnsEmpty
```

Mönstret är `metod_scenario_förväntatResultat`. Du ser vilket scenario som bröt utan att öppna koden. (`@DisplayName("...")` i JUnit 5 ger dig riktiga meningar i testrapporten om du hellre vill ha det.)

## Varför TDD?

- **Tvingar fram design**: är koden svår att testa är den troligen svår att använda också.
- **Dokumentation som alltid stämmer**: testerna beskriver vad koden faktiskt gör, inte vad du trodde att den skulle göra.
- **Regressionsskydd**: lägger du till ny funktionalitet ser du direkt om du bröt något gammalt.
- **Refaktorering utan rädsla**: gröna tester betyder trygg förändring.

## Komma igång med JUnit i Maven

Lägg `junit-jupiter` med `<scope>test</scope>` i `pom.xml`, lägg testerna i `src/test/java` och kör:

```bash
mvn test
```

Hur pom-filen ser ut i sin helhet står i [TDD med Maven](index.md#tdd-med-maven).

Ett rött test först känns bakvänt. Det är meningen: nu vet du att testet faktiskt kan säga nej.

## Övningar

1. 🟢 Implementera `isPrime(int n)` med TDD. Skriv testerna först för `1` (inte primtal), `2` (primtal), `4` (inte primtal) och `17` (primtal).
2. 🟡 Bygg en miniräknare med TDD som stöder addition, subtraktion, multiplikation och division, inklusive division med noll.
3. 🟡 Skriv tester för en metod som tar en `List<Integer>` och returnerar den med alla dubletter borttagna. Implementera sedan metoden.

## Vidare

- [Enhetstester från grunden](unit-tests.md): arbetet med JUnit steg för steg.
- [TDD i praktiken](tdd-in-practice.md): testlista, fake it och buggen först.
- [Testdubbletter](test-doubles.md): när koden pratar med något du inte vill köra på riktigt.
