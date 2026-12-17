---
title: Mockning med Mockito
description: "Gör kod som går att testa med ett interface och konstruktorinjektion, och bygg sedan låtsasobjekt med Mockito: when/thenReturn, verify, never och fel på beställning."
parent: Testa din kod
nav_order: 45
---

# Mockning med Mockito

Tomten har byggt en chatbox. Barnen skriver ett brev, en AI svarar som Tomten. Det är fint. Men hur testar du den?

Varje gång du kör ett test skulle chatboxen ringa upp en **riktig AI-tjänst** på internet. Det tar sekunder, det kostar pengar, svaret blir olika varje gång, och när nätet ligger nere blir testet rött fast din kod är felfri.

Ett bra enhetstest är **snabbt, gratis och alltid samma sak**. Så hur får vi det? Vi byter ut den riktiga AI-tjänsten mot en **låtsas-AI** i testet. För att kunna byta måste koden vara byggd på ett visst sätt. Resten av sidan handlar om hur.

## När du läst detta ska du kunna

- Känna igen kod som är svår att testa, och göra den testbar med ett interface.
- Ta emot beroenden i konstruktorn (konstruktorinjektion).
- Skriva en fake för hand och med Mockito.
- Styra svar med `when`/`thenReturn`, kontrollera anrop med `verify` och `never`, och framkalla fel med `thenThrow`.

## TL;DR

- `new` inne i en klass betyder ofta "svårtestat".
- Ett interface är kontraktet, konstruktorn tar emot det, och `main` sätter ihop allt.
- `mock(T.class)` ger dig en färdig låtsasversion av ett interface.
- Mocka det som är långsamt, dyrt eller opålitligt. Inte vanliga små klasser.

---

## Steg 1: problemet, kod som bygger sina egna beroenden

```java
public class SantaChatService {

    private final RealChatClient client = new RealChatClient();

    public String reply(String userText) {
        String prompt = "Du är Tomten, svara snällt på svenska.\n" + userText;
        return client.ask(prompt);
    }
}
```

Raden med `new RealChatClient()` är fällan. Klassen har **låst fast** sig vid den riktiga tjänsten. Det finns inget sätt att byta ut den utan att ändra i klassen.

Tänk på en pizzabagare som bara kan baka med sin egen ugn, fastmurad i väggen. Vill du smaka hans pizza utan att tända ugnen? Omöjligt. Låt honom i stället ta emot *vilken ugn som helst* när han börjar jobba, så kan du ge honom en liten testugn.

## Steg 2: interface, ett kontrakt

Ett **interface** säger *vad* som ska gå att göra, inte *hur*: "den som vill vara en chatt-klient måste kunna `ask`".

```java
package chat;

public interface ChatClient {
    String ask(String prompt);
}
```

```java
package chat;

public class RealChatClient implements ChatClient {

    @Override
    public String ask(String prompt) {
        // Här ringer den riktiga klienten tjänsten på internet.
        return "svar från tjänsten";
    }
}
```

Nu kan **vem som helst** uppfylla samma kontrakt, även en låtsas-klient i ett test. I Java skriver vi inget `I` framför namnet: interfacet heter `ChatClient` och klassen som gör jobbet på riktigt får ett beskrivande namn, som `RealChatClient`.

I verkligheten blir anropet till tjänsten långsamt och kan misslyckas, och då skulle `ask` kunna returnera en `CompletableFuture<String>`. Här håller vi det enkelt med en vanlig `String`, för principen är densamma.

## Steg 3: konstruktorinjektion

Nu ändrar vi klassen så att den **tar emot** sin klient i stället för att bygga den:

```java
public class ChatFailedException extends RuntimeException {

    public ChatFailedException(String message) {
        super(message);
    }
}
```

```java
public class SantaChatService {

    private final ChatClient client;

    public SantaChatService(ChatClient client) {
        this.client = client;
    }

    public String reply(String userText) {
        String prompt = "Du är Tomten, svara snällt på svenska.\n" + userText;
        String answer = client.ask(prompt);

        if (answer.startsWith("FAILURE")) {
            throw new ChatFailedException(answer);
        }

        return answer;
    }
}
```

Klassen frågar inte längre efter "den riktiga AI-tjänsten". Den frågar efter *något som kan `ask`*. Vem som skickas in bestämmer den som skapar klassen.

Det här kallas **Dependency Injection** (DI, beroendeinjektion): **ta emot det du behöver i konstruktorn, i stället för att bygga det själv.** När det sker i konstruktorn heter det konstruktorinjektion.

Felet vi kastar ligger i en egen klass, så att den som anropar kan fånga *just det felet*.

## Steg 4: vem bygger då allt? Composition root

Någon måste ändå skriva `new RealChatClient()` någonstans. Det stället kallas **composition root**: den enda platsen där du sätter ihop programmet, oftast `main`.

```java
public static void main(String[] args) {
    ChatClient client = new RealChatClient();
    var service = new SantaChatService(client);

    System.out.println(service.reply("Hej Tomten!"));
}
```

Resten av programmet vet inget om `RealChatClient`. I testet bygger vi ihop det på ett annat sätt, med en låtsas-klient. Samma `SantaChatService`, annan klient. I större program sköter ett ramverk uppsättningen (Spring är det vanligaste), men principen är densamma.

## Steg 5: test med en handskriven fake

```java
final class FakeChatClient implements ChatClient {

    String answer = "Ho ho ho!";
    String lastPrompt;

    @Override
    public String ask(String prompt) {
        lastPrompt = prompt;
        return answer;
    }
}
```

```java
@Test
void replyHandWrittenFakeReturnsTheAnswer() {
    var fake = new FakeChatClient();
    fake.answer = "God jul, vännen!";
    var service = new SantaChatService(fake);

    String result = service.reply("Hej Tomten!");

    assertEquals("God jul, vännen!", result);
    assertTrue(fake.lastPrompt.contains("Du är Tomten"));
}
```

Testet körs på några millisekunder, kostar ingenting och ger alltid samma svar. Fakens `lastPrompt` låter oss dessutom kontrollera *vad Tomten skickade iväg*.

## Steg 6: Mockito, en fake utan att skriva klassen

Att skriva en fake för varje interface blir tjatigt. Därför finns bibliotek som bygger dem åt dig. Vi använder **Mockito**, som är det vanligaste i Java. Lägg till det i `pom.xml`:

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.14.2</version>
    <scope>test</scope>
</dependency>
```

`mockito-junit-jupiter` drar med sig `mockito-core`. Första gången du kör får du en varning om att Mockito "is currently self-attaching". Den är ofarlig, och handlar om hur Mockito kopplar sig in i JVM:en.

```java
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;
import static org.mockito.ArgumentMatchers.anyString;

var client = mock(ChatClient.class);
when(client.ask(anyString())).thenReturn("Ho ho ho!");
```

Läs raden högt: *"När någon anropar `ask` med vilken text som helst, returnera `Ho ho ho!`."* Det är allt.

| Du vill | Du skriver |
|---|---|
| skapa en låtsas-klient | `mock(ChatClient.class)` |
| bestämma vad den svarar | `when(client.ask(anyString())).thenReturn("svar")` |
| bestämma svaret för en viss text | `when(client.ask("Hej")).thenReturn("Hej själv")` |
| kontrollera att den anropades en gång | `verify(client).ask(anyString())` |
| kontrollera att den anropades exakt n gånger | `verify(client, times(2)).ask(anyString())` |
| kontrollera att den **inte** anropades | `verify(client, never()).ask(anyString())` |
| få den att kasta ett fel | `when(client.ask(anyString())).thenThrow(new UncheckedIOException(new IOException("nätet är nere")))` |

Samma test som ovan, nu utan handskriven klass:

```java
@Test
void replyNormalAnswerReturnsTheAnswer() {
    var client = mock(ChatClient.class);
    when(client.ask(anyString())).thenReturn("God jul, vännen!");
    var service = new SantaChatService(client);

    String result = service.reply("Hej Tomten!");

    assertEquals("God jul, vännen!", result);
}
```

### Annoteringar i stället för `mock()`

Du ser ofta Mockito med annoteringar. Då slipper du skriva `mock(...)` i varje test:

```java
@ExtendWith(MockitoExtension.class)
class SantaChatServiceAnnotationTest {

    @Mock
    ChatClient client;

    @Test
    void replyReturnsTheAnswer() {
        when(client.ask("Du är Tomten, svara snällt på svenska.\nHej Tomten!")).thenReturn("Ho ho ho!");
        var service = new SantaChatService(client);

        assertEquals("Ho ho ho!", service.reply("Hej Tomten!"));
    }
}
```

`MockitoExtension` är sträng på ett sätt som är bra att känna till: ställer du in ett svar med `when(...)` som testet aldrig använder, blir det rött med `UnnecessaryStubbingException`. Det är för att hålla testerna rena.

## Fel på beställning

Tjänsten kan svara som om allt gick bra men ändå skicka en text som börjar med `FAILURE`. Det är ett fel som ser ut som ett svar. Vi testar att vår kod fångar det:

```java
@Test
void replyFailureAnswerThrowsChatFailedException() {
    var client = mock(ChatClient.class);
    when(client.ask(anyString())).thenReturn("FAILURE: slut på krediter");
    var service = new SantaChatService(client);

    assertThrows(ChatFailedException.class, () -> service.reply("Hej!"));
}

@Test
void replyNetworkDownLetsTheExceptionThrough() {
    var client = mock(ChatClient.class);
    when(client.ask(anyString())).thenThrow(new UncheckedIOException(new IOException("nätet är nere")));
    var service = new SantaChatService(client);

    assertThrows(UncheckedIOException.class, () -> service.reply("Hej!"));
}
```

Det här är kärnan i *varför* vi mockar: du kan **framkalla fel på beställning**. Försök få en riktig AI-tjänst att skicka `FAILURE` precis när du vill. Med en låtsas-klient tar det en rad.

En Java-detalj: Mockito accepterar bara kontrollerade undantag (checked exceptions) som metoden själv deklarerar med `throws`. Försöker du kasta en `IOException` från en metod som inte säger `throws IOException` får du `Checked exception is invalid for this method!`. Därför packar vi in felet i en `UncheckedIOException`.

## Verktygslådan på ett ställe

Du behöver inte ha en riktig klass för att öva på verktyget. Här en kundlista i en bar på Mos Eisley, där bara kontraktet finns:

```java
public interface CustomerList {
    int count();

    List<String> getAll();

    boolean contains(String name);

    String nextInQueue();

    void add(String name);

    void remove(String name);
}
```

```java
@Test
void nextInQueueGivesTheCustomersInOrder() {
    var customers = mock(CustomerList.class);
    when(customers.nextInQueue()).thenReturn("Luke", "Leia", "Han");

    assertEquals("Luke", customers.nextInQueue());
    assertEquals("Leia", customers.nextInQueue());
    assertEquals("Han", customers.nextInQueue());
}

@Test
void containsAnswersDifferentlyDependingOnTheName() {
    var customers = mock(CustomerList.class);
    when(customers.contains("Han")).thenReturn(true);

    assertTrue(customers.contains("Han"));
    assertFalse(customers.contains("Chewbacca"));
}

@Test
void addCanBeVerifiedAfterTheFact() {
    var customers = mock(CustomerList.class);

    customers.add("Lando");

    verify(customers).add("Lando");
    verify(customers, never()).remove(anyString());
}
```

- `.thenReturn("Luke", "Leia", "Han")` ger tre olika svar i följd.
- Har du inte sagt något om Chewbacca får du standardvärdet: `false`, `0`, en tom lista eller `null`. En mock du inte ställt in svarar "ingenting".
- Metoder som returnerar värden går att styra på samma sätt: `when(customers.count()).thenReturn(3)`.

Värt att veta: Mockito ger `null` för en `String` du inte ställt in, inte en tom sträng. En lista blir en tom lista, och `int` blir `0`. Testet nedan visar det:

```java
@Test
void unconfiguredMocksAnswerNothing() {
    var customers = mock(CustomerList.class);

    assertEquals(0, customers.count());
    assertEquals(List.of(), customers.getAll());
    assertNull(customers.nextInQueue());
}
```

> **En ärlig varning.** Här testar vi mocken själv, och det är precis det du *inte* ska göra i riktiga tester. Vi gör det med flit, för att lära oss verktyget. I alla andra exempel finns ett riktigt system som testas.

## Tumregler

1. **`new` inne i en klass betyder ofta "svårtestat".** Fråga: borde jag ta emot den här i konstruktorn?
2. **Bygg ihop allt på ett ställe**, i composition root.
3. **Mocka bara det som är långsamt, dyrt eller opålitligt:** nätverk, databas, klocka, filer. Mocka inte vanliga små klasser som `ArrayList<String>`.
4. **Ett interface är inte gratis.** Skapa det när du *behöver* byta ut något, inte för varje klass i programmet.
5. **Många mockar i ett test är en varningsklocka.** Då gör klassen troligen för mycket.

Ett interface som bara har en enda klass och ingen anledning att någonsin ha två är oftast onödigt. Men en klass som pratar med internet, en databas eller klockan ska nästan alltid ha ett.

## Prova själv

1. 🟢 Skriv ett test som anropar `customers.remove("Han")` och kontrollerar att `remove` anropades exakt en gång med `"Han"`, och att `add` aldrig anropades.
2. 🟡 Skriv ett test som bevisar att `SantaChatService` frågar AI-tjänsten exakt en gång per svar.

<details>
<summary>Lösningsförslag</summary>

1.

```java
@Test
void removeCanBeVerifiedAndNothingWasAdded() {
    var customers = mock(CustomerList.class);

    customers.remove("Han");

    verify(customers).remove("Han");
    verify(customers, never()).add(anyString());
}
```

Huvudsaken är att testet blir rött om du byter `"Han"` mot `"Luke"` i `verify`. Har du löst det på ett annat sätt är det inte fel.

2.

```java
@Test
void replyAsksTheClientOnce() {
    var client = mock(ChatClient.class);
    when(client.ask(anyString())).thenReturn("Ho ho ho!");
    var service = new SantaChatService(client);

    service.reply("Hej Tomten!");

    verify(client, times(1)).ask(anyString());
}
```

</details>

## Vidare

- [Testdubbletter](test-doubles.md): vad skillnaden mellan stub, fake och mock egentligen är.
- [Dolda beroenden: tid och slump](hidden-dependencies.md): mocka klockan och tärningen.
- [Testramverk och mock-bibliotek](test-frameworks.md): JUnit 5 jämfört med TestNG, och Mockito i två stilar.
