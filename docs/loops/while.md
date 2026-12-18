---
title: While
author: Marcus Ackre Medina
description: "while upprepar ett block så länge ett villkor är sant, och kontrollerar villkoret innan varje varv. Perfekt när du inte vet hur många varv det blir."
parent: Loopar
nav_order: 30
---
# While

Vi ska nu uppleva Upprepade Äventyr i Programmering. Vi ska utforska While-loopar! Yay! While loopar är superenkla och effektiva att använda, de kräver inte mycket av dig men de hjälper en hel del! Hur bra är inte det!

## Introduktion

Välkommen till en spännande resa in i världen av while-loopar inom programmering! I denna övning kommer vi att utforska vad while-loopar är och varför de är så värdefulla när det kommer till att upprepa kodsekvenser. Vi kommer också att diskutera fördelarna och begränsningarna med while-loopar samt deras många användningsområden. Häng med på detta äventyr där vi lär oss hur while-loopar kan göra våra programmeringsupplevelser ännu roligare!

## TL;DR

I denna övning har vi dykt in i världen av while-loopar och upptäckt deras fantastiska förmåga att upprepa kodsekvenser baserat på villkor. Med enkelhet och effektivitet gör while-loopar det möjligt för oss att skapa kraftfulla program och hantera upprepade uppgifter. Men vi måste vara försiktiga för att undvika oändliga loopar och buggar genom att uppdatera villkoret på rätt sätt.

## När du läst detta ska du kunna

- Förstå och förklara vad while-loopar är och deras relevans inom programmering.
- Diskutera fördelar och begränsningar med while-loopar.
- Identifiera olika användningsområden där while-loopar kan tillämpas.
- Skriva ett kodexempel som använder en while-loop.
- Sammanfatta viktiga insikter och rekommendationer för vidare läsning.

## Vad är en while-loop?

En while-loop är en kraftfull kontrollstruktur som används för att upprepa en kodsekvens så länge ett visst villkor är sant. Innan varje iteration utvärderas villkoret, och om det är sant, utförs kodblocket inuti loopen. När villkoret blir falskt, avslutas loopen och programmet fortsätter med den efterföljande koden.

## Fördelar

While-loopar erbjuder flera fördelar som förbättrar vår programmeringsupplevelse:

1. **Automatisk upprepning**: Genom att använda en while-loop behöver vi inte upprepa samma kod manuellt. Det sparar tid och minskar risken för fel.

2. **Lättförståeliga**: While-loopar har en tydlig struktur och enkel syntax, vilket gör dem lättförståeliga även för nybörjare.

3. **Flexibilitet**: Vi kan enkelt ändra villkoret i en while-loop för att anpassa den efter olika scenarier och ändra beteendet.

4. **Oändliga loopar**: Genom att skapa en lämpligt utformad while-loop kan vi skapa en oändlig loop, vilket kan vara användbart i vissa situationer där vi vill att en kodsekvens ska köras kontinuerligt tills vi explicit bryter ut ur loopen.

## Begränsningar

Medan while-loopar är kraftfulla har de vissa begränsningar att vara medveten om:

1. **Risk för oändliga loopar**: Om villkoret alltid är sant kan loopen köra för evigt, vilket kan leda till att programmet fryser eller inte svarar. Vi måste vara försiktiga och se till att det finns ett sätt att bryta ut ur loopen när det behövs.

2. **Uppdatering av villkor**: För att undvika oändliga loopar eller loopar som aldrig körs måste vi se till att uppdatera villkoret i while-loopen på rätt sätt.

3. **Risk för buggar**: Om vi inte är noggranna när vi skriver villkoret kan det leda till buggar och felaktigt beteende i vårt program. Noggranna tester är viktiga för att undvika sådana problem.

## Användningsområden

While-loopar har en mängd användningsområden och är särskilt användbara i följande situationer:

1. **Inmatningsvalidering**: Vi kan använda en while-loop för att validera användarinput och be användaren att ange korrekta värden tills det görs.

2. **Iteration över en samling**: Med en while-loop kan vi iterera över en samling av objekt och utföra en viss åtgärd för varje objekt tills ett visst villkor är uppfyllt.

3. **Upprepning av en kodsekvens**: While-loopar kan hjälpa oss att upprepa en kodsekvens ett visst antal gånger eller tills ett specifikt kriterium är uppfyllt.

4. **Simulering av händelser**: Med hjälp av while-loopar kan vi simulera händelser och uppdatera tillståndet på olika delar av vårt program tills ett visst villkor är uppfyllt.

## Exempel

Låt oss ta ett praktiskt exempel som visar hur vi kan använda en while-loop i Java för att räkna från 0 till 4:

```java
public class WhileExample {
    public static void main(String[] args) {
        int count = 0;
        while (count < 5) {
            System.out.println("Count: " + count);
            count++;
        }
    }
}
```

I detta exempel använder vi en while-loop för att skriva ut värdet på variabeln `count` tills `count` når värdet 5. För varje iteration ökar vi värdet på `count` med 1 och skriver ut värdet. Loopen kommer att fortsätta tills `count` når värdet 5.

```text
Count: 0
Count: 1
Count: 2
Count: 3
Count: 4
```

Observera att 5 aldrig skrivs ut. Skillnaden mot [`for`](for.md): där ligger start, villkor och steg på samma rad. Med `while` ligger de på tre ställen, vilket gör `while` bättre när det inte är en räknare som styr.

## När du inte vet hur många varv det blir

Vi halverar en portion på 1000 tills den är mindre än 1 och räknar varven. Hur många det blir vet vi inte i förväg:

```java
int portion = 1000;
int halvings = 0;
while (portion >= 1) {
    portion /= 2;
    halvings++;
}
System.out.println("Det gick att halvera " + halvings + " gånger");
```

```text
Det gick att halvera 10 gånger
```

(Heltalsdivision, så 1 / 2 blir 0 och loopen stannar. Läs om det under [Heltal](../variables/integers.md).)

## Validera inmatning

Det klassiska användningsområdet: fråga tills användaren svarar något vettigt.

```java
Scanner scanner = new Scanner(System.in);
System.out.print("Hur många Jedi finns det? ");
String input = scanner.nextLine();
int jedi = -1;
boolean valid = false;
while (!valid) {
    try {
        jedi = Integer.parseInt(input);
        valid = jedi >= 0;
    } catch (NumberFormatException e) {
        valid = false;
    }
    if (!valid) {
        System.out.print("Det var inget heltal, försök igen: ");
        input = scanner.nextLine();
    }
}
System.out.println("Då så, " + jedi + " Jedi.");
```

Skriver användaren `abc`, sedan `-3` och till slut `7`, ser det ut så här:

```text
Hur många Jedi finns det? Det var inget heltal, försök igen: Det var inget heltal, försök igen: Då så, 7 Jedi.
```

(Svaren användaren skriver syns inte här, eftersom de skrivs i terminalen, och därför står frågorna på samma rad.) Java har ingen `TryParse`, så vi fångar `NumberFormatException` i stället, se [Try, catch och finally](../exceptions/try-catch-finally.md). Behöver du fråga minst en gång är [`do-while`](do-while.md) ofta enklare.

## Körs aldrig alls

Är villkoret falskt redan från början, hoppas blocket över helt:

```java
int never = 10;
while (never < 5) {
    System.out.println("Det här skrivs aldrig ut");
}
System.out.println("Loopen hoppades över helt");
```

```text
Loopen hoppades över helt
```

Det är skillnaden mot `do-while`, som alltid kör blocket minst en gång.

## Termer

| Term | Förklaring |
|---|---|
| `while` | Loop som kontrollerar villkoret före varje varv. |
| Villkor | Ett uttryck som blir sant eller falskt. |
| Iteration | Ett varv i loopen. |
| `NumberFormatException` | Undantaget `Integer.parseInt` kastar när texten inte är ett tal. |

## Summan av kardemumman

Inte så farligt va? Glöm inte att något inuti loopen måste ändra villkoret, annars sitter du där till jul.
