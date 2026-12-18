---
title: Stringhelper
author: Marcus Ackre Medina
parent: Testa din kod
nav_order: 16
---
# Stringhelper

Stränghantering är alltid krånglig, så vi ska skapa några metoder som förenklar arbetet med
strängar. Vi ska använda TDD för att skapa dessa metoder.

# Test-Driven Development (TDD) med StringHelper i Java

Test-Driven Development (TDD) är en utvecklingsmetodik där tester skrivs innan den faktiska koden
skapas. Vi kommer att tillämpa TDD för att utveckla en klass kallad StringHelper. Denna klass
kommer att innehålla olika metoder för strängmanipulation.

Var noga med att ditt Mavenprojekt innehåller följande beroende och plugin:

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.4</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.5.2</version>
        </plugin>
    </plugins>
</build>
```

## Steg 1: Skapa projekt och StringHelper-klass

Först börjar vi med att skapa ett nytt Java-projekt i din favorit-IDE (Integrated Development
Environment). Skapa sedan en ny Java-klass med namnet `StringHelper` i paketet `com.marcusjobb`.

```java
package com.marcusjobb;

import java.util.List;

public class StringHelper {
    // Metoderna kommer här
}
```

Vi bygger metod för metod. Java har inga standardvärden för parametrar, så de metoder som ska använda
mellanslag som standardseparator får två varianter (överlagring): en utan och en med `separator`.
Metodnamn i Java skrivs med liten begynnelsebokstav, så vi kallar dem `getWord` och inte `GetWord`.
Varje skelett kastar `UnsupportedOperationException`, så att inget testar grönt av misstag.

## Steg 2: Skapa metoden getWord

Nu ska vi skapa metoden `getWord`, som returnerar ett specifikt ord från en sträng vid ett givet index. Om ett separator-tecken anges delar metoden strängen baserat på det.

```java
/** Ordet på plats index, eller "" om indexet är ogiltigt. Mellanslag är standardseparator. */
public String getWord(String text, int index) {
    throw new UnsupportedOperationException();
}

/**
 * Returnerar ett specifikt ord från en sträng vid ett givet index.
 *
 * @param text      strängen som ska delas och behandlas
 * @param index     indexet för det önskade ordet i strängen
 * @param separator tecknet som används för att dela strängen
 * @return det önskade ordet vid det givna indexet eller en tom sträng om indexet är ogiltigt
 */
public String getWord(String text, int index, char separator) {
    throw new UnsupportedOperationException();
}
```

## Steg 3: Skapa metoden stringToList

Nästa metod vi ska implementera är `stringToList`, som tar en sträng och returnerar en lista med dess ord, delade genom ett separator-tecken (mellanslag om inget anges). Varje ord trimmas.

```java
public List<String> stringToList(String text) {
    throw new UnsupportedOperationException();
}

/**
 * Delar en sträng vid ett separator-tecken och returnerar en lista med dess trimmade delar.
 *
 * @param text      strängen som ska delas och behandlas
 * @param separator tecknet som används för att dela strängen
 * @return en List<String> som innehåller delarna av den ursprungliga strängen
 */
public List<String> stringToList(String text, char separator) {
    throw new UnsupportedOperationException();
}
```

## Steg 4: Skapa metoden removeWord

Nu ska vi skapa metoden `removeWord`, som tar bort ett specifikt ord från en given text och returnerar den uppdaterade texten.

```java
/**
 * Tar bort alla förekomster av ett ord från en given text.
 *
 * @param text   den ursprungliga texten som ska bearbetas
 * @param remove ordet som ska tas bort från texten
 * @return den uppdaterade texten utan det specifika ordet
 */
public String removeWord(String text, String remove) {
    throw new UnsupportedOperationException();
}
```

## Steg 5: Skapa metoden removeWordAt

Nu ska vi implementera metoden `removeWordAt`, som tar bort ett ord från en given text baserat på dess index i texten.

```java
/**
 * Tar bort ett ord från en given text baserat på dess index i texten (0-baserat).
 *
 * @param text     den ursprungliga texten som ska bearbetas
 * @param position indexet för ordet som ska tas bort
 * @return den uppdaterade texten, eller texten orörd om indexet är ogiltigt
 */
public String removeWordAt(String text, int position) {
    throw new UnsupportedOperationException();
}
```

## Steg 6: Skapa metoden insertWordAfter

Vi kommer nu att skapa metoden `insertWordAfter`, som lägger till ett ord efter ett annat ord i en given text.

```java
/**
 * Lägger till ett ord efter ett annat ord i en given text.
 *
 * @param text  den ursprungliga texten som ska bearbetas
 * @param after ordet efter vilket det nya ordet ska läggas till
 * @param add   det nya ordet som ska läggas till
 * @return den uppdaterade texten med det nya ordet infogat efter det angivna ordet
 */
public String insertWordAfter(String text, String after, String add) {
    throw new UnsupportedOperationException();
}
```

## Steg 7: Skapa metoden swapWords

Slutligen, låt oss implementera metoden `swapWords`, som byter plats på två ord i en given text.

```java
/**
 * Byter plats på två ord i en given text.
 *
 * @param text  den ursprungliga texten som ska bearbetas
 * @param word1 det första ordet som ska byta plats
 * @param word2 det andra ordet som ska byta plats
 * @return den uppdaterade texten med de två orden bytta
 */
public String swapWords(String text, String word1, String word2) {
    throw new UnsupportedOperationException();
}
```

## Steg 8: Skapa testklassen

Nu ska vi skapa en testklass för att testa vår StringHelper-klass. Vi kommer att använda JUnit 5 för att skapa våra testfall. Metoden märkt `@BeforeEach` körs före varje test, så varje test får en ny `StringHelper`.

```java
package com.marcusjobb;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Arrays;

import static org.junit.jupiter.api.Assertions.*;

public class StringHelperTest {

    StringHelper stringHelper;

    @BeforeEach
    public void beforeEach() {
        stringHelper = new StringHelper();
    }

    @Test
    public void testGetWord() {
    }

    @Test
    public void testStringToList() {
    }

    @Test
    public void testRemoveWord() {
    }

    @Test
    public void testRemoveWordAt() {
    }

    @Test
    public void testInsertWordAfter() {
    }

    @Test
    public void testSwapWords() {
    }
}
```

Tänk först på det vanliga fallet, sedan på det som kan gå fel: index utanför listan, negativt index, ord som saknas, tomma strängar. Skriv testerna, kör dem och se dem bli röda. Först då implementerar du.

Kör dina tester innan du tittar. Är allt grönt så behöver du knappt facit, snyggt jobbat!

## Facit

Här är de implementerade metoderna för StringHelper-klassen:

<details><summary>Klicka här för att se facit</summary>

```java
package com.marcusjobb;

import java.util.Arrays;
import java.util.List;
import java.util.regex.Pattern;

public class StringHelper {

    /** Ordet på plats index, eller "" om indexet är ogiltigt. Mellanslag är standardseparator. */
    public String getWord(String text, int index) {
        return getWord(text, index, ' ');
    }

    /** Ordet på plats index, delat vid separatorn, eller "" om indexet är ogiltigt. */
    public String getWord(String text, int index, char separator) {
        String[] words = text.split(Pattern.quote(String.valueOf(separator)), -1);
        return index >= 0 && index < words.length ? words[index] : "";
    }

    /** Delar texten vid mellanslag och trimmar varje del. */
    public List<String> stringToList(String text) {
        return stringToList(text, ' ');
    }

    /** Delar texten vid separatorn och trimmar varje del. */
    public List<String> stringToList(String text, char separator) {
        return Arrays.stream(text.split(Pattern.quote(String.valueOf(separator)), -1))
                .map(String::trim)
                .toList();
    }

    /** Tar bort alla förekomster av ett ord. Mellanslagen runt om lämnas kvar. */
    public String removeWord(String text, String remove) {
        if (remove.isEmpty()) return text;
        return text.replace(remove, "");
    }

    /** Tar bort ordet på en given plats (0-baserat). Ogiltigt index lämnar texten orörd. */
    public String removeWordAt(String text, int position) {
        String trimmed = text.trim();
        if (trimmed.isEmpty()) return text;

        String[] words = trimmed.split("\\s+");
        if (position < 0 || position >= words.length) return text;

        StringBuilder result = new StringBuilder();
        for (int i = 0; i < words.length; i++) {
            if (i != position) {
                if (result.length() > 0) result.append(' ');
                result.append(words[i]);
            }
        }
        return result.toString();
    }

    /** Lägger ett ord direkt efter ett annat. */
    public String insertWordAfter(String text, String after, String add) {
        if (after.isEmpty() || add.isEmpty() || !text.contains(after)) return text;

        return text.replace(after, after + " " + add);
    }

    /** Byter plats på två ord. Saknas något av dem lämnas texten orörd. */
    public String swapWords(String text, String word1, String word2) {
        if (word1.isEmpty() || word2.isEmpty()) return text;
        if (!text.contains(word1) || !text.contains(word2)) return text;

        String placeholder = "\0";
        return text.replace(word1, placeholder).replace(word2, word1).replace(placeholder, word2);
    }
}
```

Två saker att notera. I Java kastar `text.replace("", "x")` inget fel: den stoppar in `x` mellan varje tecken (`"abc"` blir `"xaxbxcx"`). Därför kontrollerar vi tom sträng först. Och `swapWords` byter via en tillfällig markör (`"\0"`) så att andra ordet inte skrivs över av det första. Dessutom använder vi `Pattern.quote` och `-1` i `split`, så att en separator som `.` eller `|` tas som vanligt tecken och så att tomma delar sist i strängen inte försvinner.

Här är lösningen på testklassen:

```java
package com.marcusjobb;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Arrays;

import static org.junit.jupiter.api.Assertions.*;

public class StringHelperTest {

    StringHelper stringHelper;

    @BeforeEach
    public void beforeEach() {
        stringHelper = new StringHelper();
    }

    @Test
    public void testGetWord() {
        String text = "It's not wise to upset a Wookiee";

        // Vanlig test
        assertEquals("wise", stringHelper.getWord(text, 2));
        assertEquals("Wookiee", stringHelper.getWord(text, 6));
        assertEquals("Leia", stringHelper.getWord("Luke,Leia,Han", 1, ','));

        // Edge case
        assertEquals("", stringHelper.getWord(text, 10));
        assertEquals("", stringHelper.getWord(text, -1));
    }

    @Test
    public void testStringToList() {
        String text = "Luke, Leia, Han, Chewie";

        // Vanlig test
        assertEquals(Arrays.asList("Luke", "Leia", "Han", "Chewie"), stringHelper.stringToList(text, ','));

        // Edge case: fel separator, kommatecknen blir kvar
        assertEquals(Arrays.asList("Luke,", "Leia,", "Han,", "Chewie"), stringHelper.stringToList(text));
    }

    @Test
    public void testRemoveWord() {
        String text = "May the force be with you always";

        // Vanlig test
        assertEquals("May the force be with you ", stringHelper.removeWord(text, "always"));
        assertEquals("May  force be with you always", stringHelper.removeWord(text, "the"));
        // Observera att ordet tas bort, men inte mellanslaget före eller efter
        // därav "May  force be with you always" och inte "May force be with you always"

        // Edge case
        assertEquals(text, stringHelper.removeWord(text, "Java"));
        assertEquals(text, stringHelper.removeWord(text, ""));
    }

    @Test
    public void testRemoveWordAt() {
        String text = "The force is my ally";

        // Vanlig test
        assertEquals("The force my ally", stringHelper.removeWordAt(text, 2));
        assertEquals("The force is ally", stringHelper.removeWordAt(text, 3));

        // Edge case
        assertEquals(text, stringHelper.removeWordAt(text, 10));
        assertEquals(text, stringHelper.removeWordAt(text, -1));
    }

    @Test
    public void testInsertWordAfter() {
        String text = "The force is strong with this one";

        // Vanlig test
        assertEquals("The force is really strong with this one", stringHelper.insertWordAfter(text, "force is", "really"));
        assertEquals("The force is strong with the cat of this one", stringHelper.insertWordAfter(text, "with", "the cat of"));

        // Edge case
        assertEquals(text, stringHelper.insertWordAfter(text, "Java", "rocks"));
        assertEquals(text, stringHelper.insertWordAfter(text, "", "rocks"));
        assertEquals(text, stringHelper.insertWordAfter(text, "is", ""));
    }

    @Test
    public void testSwapWords() {
        String text = "Trust the Force";

        // Vanlig test
        assertEquals("Force the Trust", stringHelper.swapWords(text, "Trust", "Force"));
        assertEquals("Force the Trust", stringHelper.swapWords(text, "Force", "Trust"));

        // Edge case
        assertEquals(text, stringHelper.swapWords(text, "Java", "Force"));
        assertEquals(text, stringHelper.swapWords(text, "", "Force"));
    }
}
```

Sex tester: ett per metod, med både vanliga fall och gränsfall (`// Edge case`) i samma test. Har du skrivit andra tester än jag är det inte fel: huvudsaken är att du täckt gränsfallen.

```text
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
```

</details>

## Avslutning

Grattis! Du har nu framgångsrikt implementerat olika strängmanipulationsmetoder med hjälp av Test-Driven Development. TDD är en kraftfull metod för att säkerställa att din kod fungerar som den ska och att den är enkel att underhålla. Fortsätt utforska Java-programmering och ta dig an nya spännande utmaningar för att förbättra dina färdigheter som utvecklare!

## Obligatorisk dad joke:

Varför kunde inte astronomen som blev programmerare sluta skriva kod?
För att han hittade sig själv i en oändlig loop! 😄
