---
title: Dictionary (Hashmap)
description: "En Hashmap är Javas uppslagstabell: du slår upp ett värde med en nyckel i stället för att leta igenom en lista."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 90
---
# Dictionary (Hashmap)

Tänk dig kontakterna i mobilen: du letar upp namnet, inte rad nummer 47. Det är hela idén med en Hashmap.
Hashmap är en kraftfull datastruktur för snabb åtkomst. Det kallas även för Dictionary i vissa språk.

## När du läst detta ska du kunna

- Förstå och förklara vad en Hashmap är och dess relevans inom programmering.
- Diskutera fördelar och begränsningar med att använda en Hashmap.
- Identifiera olika användningsområden där en Hashmap kan tillämpas.
- Förstå och tolka ett kodexempel som använder en Hashmap.
- Sammanfatta viktiga insikter och rekommendationer för vidare läsning.

## Introduktion

En Hashmap är en datastruktur som tillåter oss att lagra och hämta värden baserat på nycklar. Den fungerar på ett liknande sätt som en telefonbok där vi kan slå upp ett namn (nyckel) för att få fram ett telefonnummer (värde). Hashmap är en kraftfull datastruktur inom programmering som erbjuder snabb åtkomst och effektiva sökningar. I Java finns det flera olika klasser som kan användas för att implementera en Hashmap, t.ex. `HashMap`, `TreeMap` och `LinkedHashMap`. I Detta avsnitt kommer vi att fokusera på att använda `HashMap`.

## Vad är en Hashmap?

En Hashmap är en implementation av en associativ array, där värdena lagras i par bestående av en nyckel och ett tillhörande värde. Nycklarna används för att indexera och snabbt åtkomma de tillhörande värdena. En Hashmap använder en hashfunktion för att omvandla nycklarna till index i en intern datastruktur, vilket gör det möjligt att utföra sökningar och åtkomster på ett mycket effektivt sätt.

### Fördelar

Användningen av en Hashmap erbjuder flera fördelar:

1. Snabb åtkomst: Hashmap ger snabb åtkomst till värden baserat på nycklar, vilket gör det idealiskt för applikationer där effektiva sökningar är viktiga.

2. Effektiva sökningar: Hashmap använder en hashfunktion för att indexera nycklarna, vilket resulterar i snabba sökningar även för stora datamängder.

3. Enkel implementation: Implementeringen av en Hashmap är relativt enkel, och de flesta programmeringsspråk erbjuder inbyggda klasser för att använda Hashmap.

### Begränsningar

Trots sina fördelar har en Hashmap också några begränsningar att överväga:

1. Ingen garanti för ordning: Hashmap garanterar inte ordningen av elementen, vilket kan vara en nackdel om ordningen är viktig för specifika användningsfall.

2. Potentiell minnesanvändning: Hashmap kan kräva mer minne för att hantera interna datastrukturer och hashfunktionen, särskilt för stora datamängder.

## Användningsområden

En Hashmap är användbar i många olika situationer, bland annat:

1. Datauppslagning: Hashmap används ofta för att lagra och hämta data baserat på nycklar, vilket gör det idealiskt för implementeringen av associativa arrayer.

2. Räknare: räkna hur många gånger varje ord förekommer i en text, eller hur många gånger varje kategori dyker upp (se nedan).

3. Snabb sökning och filtrering: Hashmap möjliggör snabba sökningar och filtrering av data baserat på nycklar, vilket är särskilt viktigt i applikationer med stor datamängd.

## Exempelkod - Användning av en Hashmap

Här presenteras ett kodexempel som illustrerar användningen av en Hashmap i Java:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        // Skapa en Hashmap för att lagra hjältarnas namn och deras hemvärld
        Map<String, String> heroes = new HashMap<>();

        // Lägg till värden i Hashmap
        heroes.put("Superman", "DC");
        heroes.put("Spider-Man", "Marvel");
        heroes.put("Batman", "DC");

        // Hämta hemvärlden för en specifik hjälte
        String supermanHomeWorld = heroes.get("Superman");
        System.out.println("Hemvärld för Superman: " + supermanHomeWorld);

        // Uppdatera hemvärlden för en hjälte
        heroes.put("Spider-Man", "Marvel");

        // Kontrollera om en hjälte finns i Hashmap
        if (heroes.containsKey("Batman")) {
            System.out.println("Batman finns i Hashmap.");
        }

        // Ta bort en hjälte från Hashmap
        heroes.remove("Superman");

        // Loopa genom alla hjältarnas namn och hemvärldar i Hashmap
        for (Map.Entry<String, String> entry : heroes.entrySet()) {
            String heroName = entry.getKey();
            String homeWorld = entry.getValue();
            System.out.println("Hjälte: " + heroName + ", Hemvärld: " + homeWorld);
        }
    }
}
```

### Utskrift

```text
Hemvärld för Superman: DC
Batman finns i Hashmap.
Hjälte: Spider-Man, Hemvärld: Marvel
Hjälte: Batman, Hemvärld: DC
```

Ordningen på de två sista raderna är vad `HashMap` råkade ge vid just den här körningen. Lita inte på den.

I det här exemplet använder vi `HashMap` från `java.util`-paketet för att implementera en Hashmap i Java. Vi visar hur vi kan lägga till värden med `put`, hämta värden med `get`, kontrollera om en nyckel finns med `containsKey`, ta bort värden med `remove` och iterera genom alla nycklar och värden med hjälp av en `for-each`-loop och `entrySet`-metoden.

La du märke till att du aldrig behövde loopa för att hitta ett värde? Du frågar med nyckeln och får svaret direkt. Coolt va?

## Fällor och vanliga mönster

Tre saker som brukar överraska första gången. Vi använder en telefonbok:

```java
Map<String, String> phoneBook = new HashMap<>();
phoneBook.put("Anna", "070-123 45 67");
phoneBook.put("Björn", "073-987 65 43");

System.out.println(phoneBook.get("David"));                         // null
System.out.println(phoneBook.getOrDefault("David", "okänt nummer")); // okänt nummer
System.out.println(phoneBook.put("Anna", "070-999 00 00"));          // 070-123 45 67
System.out.println(phoneBook.get("Anna"));                           // 070-999 00 00
```

1. **`get` på en nyckel som saknas ger `null`**, inte ett fel. Glömmer du kolla får du en `NullPointerException` först när du använder värdet, långt från den plats där felet uppstod. Använd `containsKey` eller `getOrDefault`.
2. **`put` skriver över.** Finns nyckeln redan ersätts värdet, och `put` returnerar det gamla värdet (eller `null` om nyckeln var ny). Det finns inget undantag att fånga, så en dubblett upptäcks inte av sig själv.
3. **`remove` returnerar det som togs bort**, eller `null` om nyckeln inte fanns.

Det vanligaste mönstret är en räknare. `merge` säger "lägg in 1, och om nyckeln redan finns: slå ihop gamla och nya värdet med `Integer::sum`":

```java
String text = "ja nej ja ja nej kanske";
Map<String, Integer> counter = new HashMap<>();
for (String ord : text.split(" ")) {
    counter.merge(ord, 1, Integer::sum);
}
System.out.println(new TreeMap<>(counter));
```

```text
{ja=3, kanske=1, nej=2}
```

Vi lägger resultatet i en `TreeMap` bara för utskriften. Ordningen i en `HashMap` är inte något du kan lita på, och vill du ha nycklarna sorterade använder du `TreeMap` från början.

## Termer

Här är en lista över termer som används i artikeln:

| Term       | Förklaring                                                                 |
| ---------- | -------------------------------------------------------------------------- |
| Hashmap    | En datastruktur som tillåter lagring och åtkomst av värden baserat på nycklar. |
| Nyckel     | En unik identifierare som används för att indexera värden i en Hashmap.       |
| Värde      | Data som lagras i en Hashmap och associeras med en specifik nyckel.         |
| Hashfunktion | En funktion som omvandlar en nyckel till ett index i en intern datastruktur. |
| Associativ array | En datastruktur som lagrar värden i par bestående av nycklar och tillhörande värden. |

## Slutsats

En Hashmap är en värdefull datastruktur som erbjuder snabb åtkomst och effektiva sökningar baserat på nycklar. Den används i en rad olika applikationer för att hantera och organisera data på ett effektivt sätt. Genom att förstå hur en Hashmap fungerar kan programmerare effektivt hantera och manipulera data i sina Java-program.

För att fortsätta lära dig mer om Hashmap och dess användning i Java-programmering rekommenderas att du utforskar Oracles officiella webbplats eller andra resurser som erbjuder fördjupad information och exempelkod om ämnet.

## TL;DR

En Hashmap är en kraftfull datastruktur som används för snabb åtkomst och effektiva sökningar baserat på nycklar. Den tillåter oss att effektivt hantera och organisera data i våra Java-program och är en viktig komponent inom programmering.
