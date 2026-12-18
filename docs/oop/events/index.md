---
title: Händelser i Java
description: "En händelse är en signal en klass skickar ut när något hänt. Andra delar av koden kan lyssna på den utan att klassen vet vem som lyssnar."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 150
has_children: true
---
# Händelser i Java

Programmera och Reagera på Spännande Händelser!

## Introduktion

I denna översikt kommer vi att dyka in i konceptet händelser i Java. Händelser är en kraftfull funktion som låter oss agera på händelser som inträffar under körningen av vårt Java-program. Genom att använda händelser kan vi skapa mer dynamiska och interaktiva applikationer. Låt oss börja med att förstå vad händelser är och varför de är så användbara inom programmering. Vidare kommer vi att upptäcka olika användningsområden där händelser kan tillämpas för att förbättra våra program.

## När du läst detta ska du kunna

- Förklara vad en händelse är och varför sändaren inte behöver veta vem som lyssnar
- Bygga en händelsekälla med ett gränssnitt, en lyssnarlista och en registreringsmetod
- Registrera lyssnare med klasser och med lambdauttryck
- Känna till `PropertyChangeSupport` som Javas färdiga mekanism för ändringshändelser

## Vad är händelser i Java?

Händelser i Java är en mekanism som låter oss reagera på specifika händelser som uppstår under programkörningen. Istället för att använda if-satser eller liknande för att kontrollera och hantera olika scenarier, kan vi definiera händelser som utlöses när något specifikt händer i vårt program.

En händelse kan vara allt från att en knapp klickas, en fil ändras, en timer slår till eller ett objekt uppdateras. Genom att använda händelser kan vi separera logiken för att hantera händelsen från den del av koden som utlöser händelsen.

## Användningsområden för händelser

Händelser är oerhört mångsidiga och kan användas i en mängd olika scenarier. Några av de mest populära användningsområdena inkluderar:

1. Grafiska användargränssnitt (GUI): Inom GUI-applikationer kan händelser användas för att hantera händelser som knappklickar, musinmatning eller fönsterfokusändringar. På så sätt blir våra användargränssnitt mer interaktiva och användarvänliga.

2. Spelprogrammering: Inom spelutveckling kan händelser användas för att hantera händelser som spelarens interaktion, karaktärsdöd eller nivåuppgradering. Det ger oss möjlighet att skapa spännande och dynamiska spelupplevelser.

3. Multitrådad programmering: I flertrådade applikationer kan händelser användas för att synkronisera och kommunicera mellan olika trådar. Det gör att våra program blir mer effektiva och svarar smidigt på användarens interaktion.

4. Kommunikation med externa enheter: Händelser kan användas för att hantera händelser som inträffar vid kommunikation med externa enheter eller system, t.ex. sensorer eller nätverksanslutningar. Det gör våra applikationer mer anpassningsbara och flexibla.

## Kodexempel - Utforska Händelser i Java

För att ge dig en bättre förståelse för hur händelser fungerar i Java, låt oss titta på ett exempel:

```java
import java.util.ArrayList;
import java.util.List;

// Definiera en händelsehanterare, det är egentligen ett interface med en metod
// som vi har som mall för delegater.
interface EventHandler {
    void handleEvent(String event);
}

// Definiera en händelsekälla
class EventSource {
    // Lista med händelsehanterare, vi har en lista för att det kan finnas flera
    // händelsehanterare som vill lyssna på händelsen.
    private List<EventHandler> eventHandlers = new ArrayList<>();

    // Registrera en händelsehanterare, alltså lägg till en händelsehanterare i listan
    public void registerEventHandler(EventHandler eventHandler) {
        eventHandlers.add(eventHandler);
    }

    // Utlös händelsen
    public void triggerEvent(String event) {
        // Loopar igenom alla lyssnare och skickar meddelanden till dem
        for (EventHandler eventHandler : eventHandlers) {
            eventHandler.handleEvent(event);
        }
    }
}

// En exempelklass som implementerar EventHandler
class ExampleEventHandler implements EventHandler {
    @Override
    // Händelsemottagare
    public void handleEvent(String event) {
        System.out.println("Händelse mottagen: " + event);
    }
}

public class Main {
    public static void main(String[] args) {

        // Skapa en händelsekälla
        EventSource eventSource = new EventSource();

        // Skapa en händelsehanterare
        EventHandler eventHandler = new ExampleEventHandler();

        // Registrera händelsehanteraren hos händelsekällan
        eventSource.registerEventHandler(eventHandler);

        // Utlös en händelse
        eventSource.triggerEvent("OMG!!!! En händelse har inträffat");
    }
}
```

I detta exempel definierar vi en händelsehanterare genom att skapa ett gränssnitt `EventHandler` med metoden `handleEvent`. Vi skapar också en händelsekälla `EventSource` som kan registrera händelsehanterare och utlösa händelser. Sedan skapar vi en exempelklass `ExampleEventHandler` som implementerar `EventHandler` och skriver ut ett meddelande när en händelse mottas.

I `Main`-klassen skapar vi en instans av `EventSource`, en instans av `ExampleEventHandler` och registrerar händelsehanteraren hos händelsekällan. När vi sedan utlöser en händelse genom att anropa `triggerEvent`-metoden på händelsekällan, kommer `ExampleEventHandler` att reagera genom att skriva ut ett meddelande.

Detta är bara ett grundläggande exempel på hur händelser kan användas i Java. I praktiken kan de vara mycket kraftfulla och användas för att skapa interaktion och dynamik i programmet.

## Varför inte en publik lista?

Du kan frestas att göra listan med lyssnare `public`, så att vem som helst kan skriva `source.handlers.add(...)`. Gör inte det. Då kan yttre kod också skriva `source.handlers.clear()` och radera alla andras lyssnare av misstag, eller gå igenom listan och anropa dem själv. Håll listan `private` och släpp bara ut en registreringsmetod (som `registerEventHandler` ovan). Det är samma skydd som `event`-nyckelordet ger i C#, där utifrån bara tillåts `+=` och `-=`.

Eftersom `EventHandler` har exakt en metod går det också att registrera en lambda i stället för en egen klass:

```java
eventSource.registerEventHandler(event -> System.out.println("Lambda fick: " + event));
```

Ett fullständigt exempel med flera händelser finns i [Exempel](examples.md).

## Javas färdiga mekanism: PropertyChangeSupport

Du behöver inte alltid bygga lyssnarlistan själv. Paketet `java.beans` har `PropertyChangeSupport`, som sköter listan och anropen åt dig, och som är standardlösningen för "ett värde har ändrats":

```java
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;

class Hero {
    private final PropertyChangeSupport changes = new PropertyChangeSupport(this);
    private int level = 1;

    public void addPropertyChangeListener(PropertyChangeListener listener) {
        changes.addPropertyChangeListener(listener);
    }

    public void removePropertyChangeListener(PropertyChangeListener listener) {
        changes.removePropertyChangeListener(listener);
    }

    public int getLevel() { return level; }

    public void levelUp() {
        int old = level;
        level++;
        changes.firePropertyChange("level", old, level);   // gammalt och nytt värde skickas med
    }
}
```

```java
Hero hero = new Hero();
hero.addPropertyChangeListener(e ->
        System.out.println(e.getPropertyName() + " gick från " + e.getOldValue() + " till " + e.getNewValue()));

hero.levelUp();
hero.levelUp();
```

```text
level gick från 1 till 2
level gick från 2 till 3
```

Lyssnaren är ett funktionellt gränssnitt, så en lambda räcker. Det är samma tänk som `Hero` med `LevelUp`-eventet i C#-boken: hjälten vet inte vad som händer när den levlar upp, bara att den ska säga till. (Klassen `java.util.Observable` som du kan stöta på i gammal kod är markerad som föråldrad sedan Java 9, välj `PropertyChangeSupport` eller ditt eget gränssnitt.)

## TL;DR

- En händelse är en signal en klass skickar ut när något hänt. Andra delar av koden lyssnar utan att sändaren känner till dem.
- Java har inget `event`-nyckelord: du bygger en lyssnarlista av ett funktionellt gränssnitt, håller den `private` och släpper bara ut en registreringsmetod.
- Lyssnare registreras som klasser eller lambdor. Namnge händelser i dåtid: det som redan hänt.
- `PropertyChangeSupport` är den färdiga varianten för ändrade värden.

## Summering

Händelser i Java ger oss en fantastisk möjlighet att skapa mer interaktiva och dynamiska program. Genom att separera logiken för att hantera händelser från den del av koden som utlöser händelsen, blir våra program mer modulära och lättare att underhålla. Använd händelser för att förbättra dina grafiska användargränssnitt, skapa spännande spelupplevelser, optimera flertrådade applikationer och kommunicera med externa enheter. Genom att använda händelser kan du ge dina Java-program en extra dimension av funktionalitet och interaktivitet!

Tänk dörrklocka. Du sitter inte och stirrar på dörren hela dagen, du väntar på pling.

## Obligatorisk dad joke:

Varför använde Java-programmeraren glasögon?

För att se bättre Exception!
