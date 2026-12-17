---
title: "UI-arkitektur"
description: "Hur delar man upp ett program med ett användargränssnitt? Översikt och jämförelse av MVC, MVP, MVVM, Flux/Redux och MVU — med tidslinje, gemensamt exempel och en tabell över när du väljer vilket."
parent: Designmönster
nav_order: 30
has_children: true
---

# UI-arkitektur: från MVC till Flux

Varje program med ett användargränssnitt måste lösa samma problem: användaren gör något, data ändras, och skärmen ska visa den nya datan. Det låter enkelt, men om du lägger allt i samma klass får du snabbt ett God Object där knapptryck, affärsregler och databasanrop är ihoptrasslade.

UI-arkitekturerna i den här avdelningen är olika svar på frågan *hur delar vi upp det där?* De har vuxit fram ur varandra under nästan 50 år, och varje nytt mönster är en reaktion på något som skavde i det förra. Förstår du *varför* de uppstod blir det mycket lättare att välja rätt — och att känna igen mönstret i ett ramverk du aldrig sett förut.

Den här sidan ger översikten och jämförelsen. Varje mönster har sedan en egen sida med diagram, förklaring, mappstruktur och kod som kompilerar. Exemplen är vanlig Java utan ramverk: ett fönsterbibliotek eller ett webbramverk byter ut konsolen mot riktiga knappar, men mönstret är detsamma.

## När du läst detta ska du kunna

- Förklara skillnaden mellan MVC, MVP, MVVM, Flux/Redux och MVU
- Känna igen typisk mappstruktur för varje mönster
- Välja ett rimligt mönster för en ny applikation — och motivera valet

## Tidslinjen

```mermaid
timeline
    title Från MVC till MVU
    1979 : MVC i Smalltalk
    1996 : MVP (Taligent)
    1999 : Webb-MVC "Model 2" (Java)
    2004 : Presentation Model (Fowler)
    2005 : MVVM (WPF)
    2012 : Elm - grunden till MVU
    2014 : Flux (Facebook)
    2015 : Redux
```

**Så läser du tidslinjen:** åren visar när mönstret fick sitt namn eller sin första stora implementation, inte när det blev populärt. Sidorna följer sedan *släktlinjerna* snarare än exakt kronologi: först MVC, sedan grenen MVP → MVVM som växte fram i skrivbordsappar, och sist grenen Flux → Redux → MVU som bygger på enkelriktat dataflöde.

## Tre frågor som skiljer mönstren åt

Alla mönster nedan delar upp koden i ungefär samma tre delar: **data** (modellen), **det användaren ser** (vyn) och **något däremellan**. Det som skiljer dem är svaren på tre frågor:

1. **Var bor state?** — I en modell som kan ändras? I en ViewModel? I en enda central store?
2. **Vem får ändra den?** — Vem som helst, bara en controller/presenter, eller bara en ren funktion (reducer)?
3. **Hur når ändringen vyn?** — Vyn lyssnar på modellen, presentern pushar till vyn, databindning, eller hela vyn ritas om från ny state?

Håll de frågorna i huvudet medan du läser — de är nyckeln till [tabellen längst ner](#vilket-ska-jag-välja).

## Mönstren — läs dem i ordning

1. [MVC](mvc.md) — Smalltalk 1979, där allt började
2. [MVP](mvp.md) — testbar logik med en dum vy
3. [MVVM](mvvm.md) — ViewModel och databindning
4. [Komponentarkitektur](components.md) — parametrar nedåt, händelser uppåt, delad state i en tjänst
5. [Flux och Redux](flux-redux.md) — enkelriktat dataflöde
6. [MVU](mvu.md) — Elm-arkitekturen, rena funktioner hela vägen

Webb-MVC (en ny HTML-sida per förfrågan) hör hemma i webbramverken och tas inte upp här. Varje sida börjar med vilket problem i det förra mönstret den löser, så det går också bra att hoppa in direkt.

## Exemplet: en kundvagn

För att kunna jämföra använder alla mönster samma lilla domän: en kundvagn där man kan lägga till och ta bort varor. Det här är **modellen** — ren Java, ingen UI-kod. Den används av [MVC](mvc.md), [MVP](mvp.md) och [MVVM](mvvm.md).

```java
import java.util.ArrayList;
import java.util.List;

// Modellen: data + regler. Den vet ingenting om skärmar, knappar eller HTTP.
public class Kundvagn {
    private final List<String> varor = new ArrayList<>();
    private final List<Runnable> lyssnare = new ArrayList<>();

    public List<String> getVaror() { return List.copyOf(varor); }

    // Modellen ropar ut att den ändrats – vem som lyssnar är inte dess problem
    public void vidÄndring(Runnable lyssnare) { this.lyssnare.add(lyssnare); }

    public void läggTill(String vara) {
        varor.add(vara);
        meddelaLyssnare();
    }

    public void taBort(String vara) {
        if (varor.remove(vara)) meddelaLyssnare();
    }

    private void meddelaLyssnare() { lyssnare.forEach(Runnable::run); }
}
```

Lägg märke till `vidÄndring(Runnable)` — det är [Observer-mönstret](../gof/behavioral/observer.md), handgjort eftersom Java saknar `event`. Det är ryggraden i klassisk MVC, och det är exakt det som Flux och MVU senare gör sig av med.

## Fler du kommer stöta på

- **MVI (Model-View-Intent)** — MVU-tanken från JavaScript-biblioteket Cycle.js (2015), mycket vanlig i Android-utveckling. *Intent* motsvarar meddelanden.
- **Presentation Model** — Fowlers namn (2004) på det som blev MVVM. Dyker upp i äldre litteratur.
- **Supervising Controller / Passive View** — de två varianterna av MVP (se [MVP](mvp.md#passive-view-eller-supervising-controller)).
- **Atom-baserad state** (Jotai, Recoil, Signals) — i stället för en stor store har varje litet värde sin egen prenumeration, och härledda värden räknas om automatiskt.

## Vilket ska jag välja?

| Mönster | Typisk plattform | Var bor state? | Hur når ändringen vyn? | Välj när | Undvik när |
|---|---|---|---|---|---|
| [MVC](mvc.md) (klassisk) | Smalltalk, äldre GUI | Muterbar modell | Vyn lyssnar på modellen | Du vill förstå grunden | Stora appar — event-spaghetti |
| Webb-MVC | Webbramverk (t.ex. Spring MVC) | Databas / tjänster | Ny HTML per förfrågan | Serverrenderade sajter, SEO, många sidor | Mycket interaktivitet i webbläsaren |
| [MVP](mvp.md) | Skrivbordsappar utan databindning | Modell, presentern synkar | Presentern anropar vyn | Logiken ska vara testbar | Plattformen har bra databindning |
| [MVVM](mvvm.md) | Plattformar med databindning | ViewModel | Databindning | Du har databindning | Plattform utan databindning |
| [Komponenter](components.md) + delad tjänst | Komponentbaserade gränssnitt | Komponenten / tjänst | Re-render vid ändring | De flesta komponentappar | — börja alltid här |
| [Flux/Redux](flux-redux.md) | React, Redux | En central store | Vyn selectar ny state | Mycket delad state, spårbarhet, stort team | Små appar — boilerplaten kostar mer än den ger |
| [MVU](mvu.md) | Elm och MVU-bibliotek | En enda immutabel modell | Vyn är en funktion av modellen | Du gillar funktionell stil och förutsägbarhet | Teamet är vant vid MVVM och verktygen saknas |

En tumregel: **välj det mönster plattformen är byggd för.** Att tvinga in MVP på en plattform med bra databindning, eller Redux i en liten app, ger dig all kostnad och lite av vinsten.

Snurrar förkortningarna ihop sig? Helt rimligt. Följ bara vem som får säga till vem, så klarnar det.

## TL;DR

- Alla mönstren delar upp **data**, **vy** och **något däremellan** — skillnaden är var state bor, vem som får ändra den och hur ändringen når vyn.
- **MVC** (1979): vyn lyssnar på modellen. **Webb-MVC**: ingen lyssnar — ny HTML per förfrågan.
- **MVP**: vyn är dum och nås via ett interface, presentern gör allt. Bra för testbar logik.
- **MVVM**: ViewModel känner inte till vyn, databindningen synkar.
- **Flux/Redux**: enkelriktat flöde, en store, rena reducers.
- **MVU**: hela appen är `Model → View → Meddelande → Update → Model`. Rena funktioner hela vägen.
