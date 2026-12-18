---
title: Polymorfism
description: "Polymorfism betyder många former: objekt av olika klasser som delar ett gränssnitt kan hanteras på samma sätt. Här får du överblicken över kapitlet."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 90
has_children: true
---
# Polymorfism

## Introduktion

Polymorfism är en av de mest betydelsefulla egenskaperna inom objektorienterad programmering. Ordet "polymorfism" härstammar från de grekiska orden "poly" som betyder "många" och "morphe" som betyder "form". Denna egenskap möjliggör en flexibel och kraftfull hantering av objekt genom att låta objekt av olika klasser eller som implementerar samma interface behandlas som om de vore av samma typ.

## Beskrivning av Polymorfism

I objektorienterad programmering innebär polymorfism att objekt som tillhör en gemensam familj av klasser eller implementerar samma interface kan hanteras på ett enhetligt sätt, oavsett deras specifika implementering. Detta ger utvecklare förmågan att skapa en lista av olika objekt från samma familj och kunna arbeta med dem på ett enhetligt sätt. Genom denna flexibilitet möjliggörs ett mer dynamiskt och utbytbart system.

## Fördelar med Polymorfism

Polymorfism ger oss en mängd fördelar inom objektorienterad programmering, vilket inkluderar:

- **Modulär utveckling**: Genom att använda polymorfism kan olika delar av ett program behandlas som utbytbara moduler. Det gör det möjligt att byta ut och uppgradera delar av programmet utan att behöva ändra andra delar, vilket resulterar i en mer flexibel och underhållsvänlig kodbas.

- **Återanvändbarhet**: Genom att hantera objekt av olika klasser som om de vore av samma typ, kan vi skapa metoder och funktioner som kan hantera olika typer av objekt utan att behöva skapa separata metoder för varje typ. Detta sparar tid och minskar duplicering av kod, vilket främjar återanvändbarhet.

- **Pluginsystem**: Polymorfism möjliggör enkelt integrering av plugins eller tillägg till ett program utan att behöva göra omfattande ändringar i befintlig kod. Genom att definiera gemensamma gränssnitt kan nya funktionaliteter läggas till utan att påverka den befintliga koden, vilket ger programmet en ökad flexibilitet och utökad funktionalitet.

Polymorfism är en kraftfull teknik som ger utvecklare möjligheten att skapa mer flexibla, skalbara och underhållbara program. Genom att förstå och använda polymorfism kan vi utveckla robusta och dynamiska program som kan anpassas och utökas på ett enklare sätt.

## Positiva och Negativa Effekter av Polymorfism

- **Positiva effekter**: Polymorfism ger oss möjligheten att skapa mer flexibla och skalbara program. Genom att använda polymorfism kan vi skapa program som kan anpassa sig till förändringar och utvecklas över tiden. Detta gör det möjligt för oss att skapa mer dynamiska och utbytbara system.

- **Negativa effekter**: Polymorfism kostar minne och prestande, minimalt men dock tillräckligt för att det ibland ska kännas som ett hinder. Det beror på att ett anrop via en basklass eller ett interface måste slå upp vilken metod som faktiskt ska köras, och på att man ofta får fler små klasser att hålla reda på. Polymorfism kan orsaka komplicerade beroenden mellan klasser, vilket kan göra det svårt att förstå och underhålla koden. Detta kan undvikas genom att använda polymorfism på ett effektivt sätt.

Säg "låt" till en hund och en katt och du får två olika konserter. Samma uppmaning, olika svar. Det är polymorfism.

## När du läst detta ska du kunna

- Förklara vad polymorfism är med egna ord
- Skilja på deklarerad typ och faktisk typ
- Välja mellan arv med `@Override`, en abstrakt klass och ett interface

## Tre vägar till polymorfism

Kapitlet går igenom tre sätt att få "samma anrop, olika svar":

| Väg | Passar när | Sida |
|-----|------------|------|
| Vanligt arv och `@Override` | Subklasserna är en särskild sorts av basklassen och delar kod | [Grunderna](basics.md) |
| Abstrakt klass | Basklassen ska ha färdig, delad kod *och* tvinga subklasserna att fylla i resten | [Abstrakta klasser](abstract-classes/index.md) |
| Interface | Helt olika klasser ska kunna lova samma kontrakt, och en klass kan implementera flera | [Interfaces](interfaces/index.md) |

Börja med [Grunderna](basics.md). Resten bygger vidare på det.

## Testa dig själv

1. Du skriver `Animal a = new Dog("Fido"); a.makeSound();` och `Dog` har skrivit över `makeSound`. Vilken version körs?
2. Varför kompilerar inte `a.bite()` när `bite()` bara finns på `Dog`?
3. Vad avgör vilken `makeSound` som körs: variabelns deklarerade typ eller objektets faktiska typ?

<details>
<summary>Lösningsförslag</summary>

1. `Dog`s version. Java väljer metod efter objektets faktiska typ när programmet körs.
2. Kompilatorn tittar på den deklarerade typen, `Animal`, och `Animal` har ingen `bite()`. Kolla typen med `a instanceof Dog dog` om du vill åt den.
3. Den faktiska typen avgör vilken *metod* som körs, den deklarerade typen avgör vilka metoder du *får* anropa.

</details>

## Summan av kardemumman

Du är på väg att behärska polymorfism och objektorienterad programmering! Genom att omfamna denna kraftfulla egenskap kan du skapa mjukvarulösningar med många former och möjligheter. Låt din kreativitet blomstra och skapa program som kan anpassa sig till förändringar och utvecklas över tiden. Du är på rätt väg mot framgång som programmerare, och polymorfism är en av nycklarna som kommer att öppna dörrar till en spännande och dynamisk programmeringsvärld! Fortsätt utforska och utveckla dina färdigheter, och kom ihåg att programmering är roligt och givande!
