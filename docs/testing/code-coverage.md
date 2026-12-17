---
title: Testtäckning
description: "Hur mycket av koden körs när testerna går? Mät med JaCoCo, läs rapporten, och lär dig varför 100 % inte betyder att koden är rätt."
parent: Testa din kod
nav_order: 140
---

# Testtäckning (code coverage)

"Hur mycket av min kod har jag egentligen testat?" Det svarar **testtäckning** på. Men siffran är lättare att missförstå än att läsa, så vi börjar med att mäta och slutar med att försöka lura den.

## När du läst detta ska du kunna

- mäta täckning med Maven och JaCoCo
- läsa en rapport och skilja line coverage från branch coverage
- förklara varför ett test utan `assert` ger hög täckning men inget skydd

## TL;DR

- Täckning = hur stor del av koden som **kördes** under testerna. Inte hur mycket som **kontrollerades**.
- `mvn clean verify` med JaCoCo-pluginet ger en HTML-rapport i `target/site/jacoco/index.html`.
- Använd täckning som en ficklampa: den visar var det är mörkt. Den är inget betyg.

---

## Pluginet

Täckningen mäts av **JaCoCo** (Java Code Coverage). Det är ett Maven-plugin som hakar på när testerna körs, och det ligger i `pom.xml`, inte i koden:

```xml
<build>
  <plugins>
    <plugin>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.5.2</version>
    </plugin>
    <plugin>
      <groupId>org.jacoco</groupId>
      <artifactId>jacoco-maven-plugin</artifactId>
      <version>0.8.16</version>
      <executions>
        <execution>
          <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
          <id>report</id>
          <phase>verify</phase>
          <goals><goal>report</goal></goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

Två steg: `prepare-agent` gör att testerna körs med en mätare ("agent") som skriver ner vilka rader som kördes, och `report` gör om den filen till en rapport. Versionerna är de vi körde (JaCoCo 0.8.16, Surefire 3.5.2 med JUnit 5.11.4 på JDK 21). Kolla vilka som gäller när du skriver din egen `pom.xml`.

Till skillnad från C#, där du lägger till ett paket i testprojektet, ändrar du här bara bygget. Testkoden är orörd.

## Mät

Stå där din `pom.xml` ligger:

```bash
mvn clean verify
```

Testerna körs som vanligt, och rapporten hamnar i `target/site/jacoco/`:

| Fil | Vad |
|-----|-----|
| `index.html` | Rapporten du läser i webbläsaren, med klick ner till varje klass och rad |
| `jacoco.csv` | En rad per klass, bra för att jämföra siffror |
| `jacoco.xml` | Samma data för verktyg, till exempel i CI |

JaCoCo skriver mätdatan till `target/jacoco.exec`, och den filen **läggs till på** vid varje körning. Därför `clean`: utan det blandas gamla och nya körningar, och siffrorna blir för fina. Lägg `target/` i `.gitignore`. (Rapporten skapas i fasen `verify`, så `mvn test` ensamt ger ingen.)

JaCoCo är alltså både mätaren och rapportverktyget. I C#-boken behövs ett separat verktyg (ReportGenerator) för HTML-rapporten, här följer den med.

## Läs rapporten

| Siffra | Betyder |
|--------|---------|
| **Line coverage** | Hur många rader som kördes minst en gång |
| **Branch coverage** | Hur många vägar genom `if`, `?:` och `switch` som kördes |

Rapporten har en rad per klass. Klicka på en klass och en metod och du ser koden: grön rad kördes, röd rad kördes aldrig, och gul rad kördes men bara delvis (bara en av vägarna i ett `if`). Börja med de röda och de gula. Det är ställen där ingen test skulle märka om du gjorde fel.

## Branch coverage säger mer

En klass som sätter etikett efter ålder:

```java
public class AgeLabel {

    public String of(int age) {
        return age >= 18 ? "vuxen" : "barn";
    }
}
```

Och ett enda test:

```java
class AgeLabelTest {

    @Test
    void of_18_returnsAdult() {
        var sut = new AgeLabel();

        assertEquals("vuxen", sut.of(18));
    }
}
```

Så här såg raden för `AgeLabel` ut i `jacoco.csv` (utdrag, kolumnerna är `BRANCH_MISSED,BRANCH_COVERED,LINE_MISSED,LINE_COVERED`):

```
AgeLabel   1,1,0,2
```

Alla rader kördes (0 missade av 2), men av de två vägarna kördes bara en: 1 missad och 1 täckt, alltså 50 % branch coverage. Raden kördes, men `"barn"` aldrig. Line coverage ser grön ut, branch coverage avslöjar luckan.

Lägg till ett andra test, `of(17)` som ska ge `"barn"`, och kör igen: raden blir `0,2,0,2`, alla vägar täckta.

## Siffran kan ljuga

100 % täckning betyder att alla rader har körts. Det betyder inte att något har kontrollerats. Verktyget räknar bara vilka rader som kördes. Det tittar aldrig på om testet har en `assert`.

Kolla den här klassen:

```java
public class AgeCheck {

    public boolean isAdult(int age) {
        return age >= 18;
    }
}
```

Och det här testet:

```java
class AgeCheckTest {

    @Test
    void isAdult_runsButChecksNothing() {
        var sut = new AgeCheck();

        sut.isAdult(18);   // ingen assert
    }
}
```

Det blir grönt, och alla rader i `AgeCheck` räknas som körda (`0,2` för line coverage), trots att testet aldrig frågar vad metoden svarade. Skulle metoden returnera fel värde märker ingen det.

En skillnad mot C#: JaCoCo räknar även jämförelsen `age >= 18` som en gren, eftersom den blir ett villkorligt hopp i bytekoden. Därför visar `AgeCheck` också 50 % branch coverage med det här enda testet. Raderna ser grönna ut, men en gren syns som ofullständig. Det är ändå ingen ersättning för en `assert`: grenen räknas som täckt så snart den *körs*, inte när någon kollar vad den gav.

Så här fångar du felet på riktigt: testa gränsvärdena. JUnit 5 har parametriserade tester för det (`@ParameterizedTest` ingår i `junit-jupiter`):

```java
class AgeCheckEdgeTest {

    @ParameterizedTest
    @CsvSource({
            "17, false",   // strax under gränsen
            "18, true",    // exakt på gränsen
            "19, true"     // strax över gränsen
    })
    void isAdult_edgeCases(int age, boolean expected) {
        var sut = new AgeCheck();

        boolean actual = sut.isAdult(age);

        assertEquals(expected, actual);
    }
}
```

Ändra nu `>=` till `>` i `isAdult`. Testet utan `assert` är fortfarande grönt (vi körde det ensamt, och raderna är fortfarande `0,2`), men raden `[2]` (18, true) i `AgeCheckEdgeTest` blir röd: `expected: <true> but was: <false>`. Det är gränsvärdet som fångar felet, inte täckningen.

| Täckningen är... | ...betyder |
|---|---|
| **Låg** (till exempel 20 %) | Stora delar av koden har aldrig körts i ett test. En bra varningslampa. |
| **Hög** (till exempel 95 %) | Mycket har körts. Det betyder inte att det är rätt. |
| **100 %** | Alla rader har körts. Gränsvärdena kan fortfarande vara fel. |

## Proffsens tips

Sätt inte "minst 80 % täckning" som mål för teamet utan eftertanke. Då skrivs test utan `assert` för att komma över strecket, och siffran slutar betyda något. Använd täckningen till att hitta det du glömt, och granska *testerna* i code review: kollar de något?

Liknelsen: täckningen är en ficklampa i ett mörkt förråd. Den visar vilka hyllor du aldrig tittat på, men den säger inget om att sakerna du ser är fina.

## Nästa steg

- Kör täckningen automatiskt i [tester i CI](tests-in-ci.md).
- Ett test som blinkar rött och grönt förstör förtroendet för alla andra: [flaky tests](flaky-tests.md).

## Övningar

1. 🟢 Mät täckningen i ett eget Maven-projekt med `mvn clean verify`. Vilken klass har lägst line coverage i rapporten?
2. 🟢 Skriv ett test för `AgeLabel` som täcker den andra vägen och mät igen. Vad blir branch coverage?
3. 🟡 Ändra `>=` till `>` i `isAdult` och kör bara testet utan `assert` (`mvn test -Dtest=AgeCheckTest`). Blir det grönt? Vad lär det dig om vad täckning mäter?
