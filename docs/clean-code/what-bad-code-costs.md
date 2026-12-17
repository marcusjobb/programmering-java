---
title: Vad dålig kod kostar
description: "Dålig kod är inget estetiskt problem utan ett ekonomiskt. Teknisk skuld, ett riktigt haveri och en bokningsmetod där du ska lägga till en rabatt."
parent: Ren kod
nav_order: 10
---

# Vad dålig kod kostar

Dålig kod är inget estetiskt problem. Det är ett ekonomiskt problem, och ibland ett väldigt dyrt sådant. Vi börjar med koden och räknar på fakturan efteråt.

## När du läst detta ska du kunna

- Skilja på teknisk skuld och röra
- Förklara varför dålig kod kostar pengar även när den fungerar
- Hitta och motivera de dyraste problemen i en metod du ska ändra

## Fjällstugans bokningssystem

Fjällstugan hyr ut stugor. Bokningssystemet skrevs 2014 av Pelle. Det fungerar, kunderna betalar, och ingen har klagat. Pelle har slutat.

Du har fått en uppgift: **lägg till barnrabatt**. Det här är metoden du måste ändra i:

```java
package costs;

import java.math.BigDecimal;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

public class BookingHandler {
    public static List<String> bookings = new ArrayList<>();

    public BigDecimal book(String n, LocalDate d, int a, int t, boolean f) {
        BigDecimal tot = BigDecimal.ZERO;
        for (int i = 0; i < a; i++) {
            BigDecimal p = BigDecimal.ZERO;
            if (t == 1) p = new BigDecimal("895");
            else if (t == 2) p = new BigDecimal("1295");
            else if (t == 3) p = new BigDecimal("2450");

            LocalDate dag = d.plusDays(i);
            if (dag.getDayOfWeek() == DayOfWeek.FRIDAY || dag.getDayOfWeek() == DayOfWeek.SATURDAY)
                p = p.multiply(new BigDecimal("1.25"));
            tot = tot.add(p);
        }
        if (a >= 7) tot = tot.multiply(new BigDecimal("0.9")); // veckorabatt
        if (f) tot = tot.subtract(new BigDecimal("150"));
        bookings.add(n + ";" + d + ";" + a + ";" + tot);
        System.out.println("Bokat: " + n + " " + tot + " kr");
        return tot;
    }
}
```

Koden kompilerar och körs. Tre nätter i typ 2 från fredag 18 december 2026 ger:

```java
var hanterare = new BookingHandler();
hanterare.book("Kalle", LocalDate.of(2026, 12, 18), 3, 2, false);
```

```text
Bokat: Kalle 4532.50 kr
```

Läs metoden en gång till. Hur lång tid tog det innan du förstod vad `f` betyder? Gissade du rätt? (Pelle menade "stammis". Det står ingenstans.)

## Smell-jakt

För varje problem du hittar i `book`, svara på tre frågor:

1. **Vad** är det? Ge det ett namn.
2. **Vad kostar det?** Vilken ändring blir dyrare eller farligare på grund av det?
3. **Fixa nu, senare eller aldrig?** Motivera.

Försök hitta minst fem innan du läser vidare.

<details>
<summary>Lösningsförslag</summary>

Det här är *en* möjlig lista. Har du hittat andra, eller prioriterat annorlunda med ett bra resonemang, är det lika rätt.

| Problem | Vad det kostar | Förslag |
|---|---|---|
| Kryptiska namn: `n`, `d`, `a`, `t`, `f` | Varje läsare måste gissa. Barnrabatten blir en sjätte parameter i samma stil | **Nu.** Billigt och ofarligt med en IDE |
| Typkod som `int` (`t == 1`) | Ingen vet vilka rumstyper som finns. Ett nytt rum kräver ändring mitt i prislogiken | Senare, när rumstyperna ändras (en `enum` är ett första steg, se [Enum](../variables/enum.md)) |
| Magiska tal: `895`, `1.25`, `0.9`, `150`, `7` | Priserna går inte att hitta eller ändra utan att läsa all kod | Nu för de tal barnrabatten påverkar |
| Flagg-argument (`boolean f`) | Metoden gör olika saker beroende på en boolean. Nästa flagga gör det värre | **Nu**, innan barnrabatten blir flagga nummer två |
| Flera ansvar: pris, lagring och utskrift i samma metod | Du kan inte räkna ut ett pris utan att spara en bokning och skriva till konsolen. Omöjligt att testa rent | Nu, åtminstone att bryta ut prisberäkningen |
| Publik statisk lista | Delat tillstånd. Vem som helst kan ändra den, och tester påverkar varandra | Senare |
| Bokningen sparas som en sträng med semikolon | Ett namn som innehåller `;` förstör raden, och formatet finns bara i en sträng | Dokumentera nu, fixa senare |

**Buggen som kanske inte är en bugg:** en stammis som bokar 0 nätter får priset −150 kr. Vi körde det: `Bokat: Stammis -150 kr`. Är det en bugg? Antagligen. Men innan du rättar den: finns det någon annan del av systemet, eller en kund, som förlitar sig på beteendet?

*Skillnad mot C#-versionen av boken:* där ligger ett smell i att `DateTime.ToShortDateString()` beror på datorns språkinställning. I Java skriver `LocalDate.toString()` alltid ISO-format (`2026-12-18`), så just det problemet finns inte här. Strängen med semikolon är ändå ett dåligt sätt att spara en bokning.

</details>

## Prioritera: vad fixar du, och vad låter du vara?

Du har en dag på dig innan barnrabatten ska ut. Du kan inte fixa allt, och du ska inte försöka. Tre frågor brukar hjälpa:

- **Vilka problem måste bort för att du ska våga göra ändringen?** De är en del av uppgiften, inte en extra kostnad.
- **Vilka är fula men ofarliga?** Låt dem vara. Skriv en rad om dem i backloggen.
- **Vilka ligger utanför det du rör?** Scoutregeln säger "lämna koden lite bättre än du hittade den". Lite. Inte hela lägret.

Den som städar allt på en gång utan säkerhetsnät är inte noggrann. Den är farlig. Säkerhetsnätet är tester, och det kommer vi till i [Refaktorering](refactoring.md).

## Teknisk skuld och röra

Begreppet *teknisk skuld* myntades av Ward Cunningham 1992. Idén är att leverera kod som ännu inte speglar hur du egentligen förstår problemet är som att **ta ett lån**. Du får fart nu, och du betalar ränta varje gång någon måste arbeta i den koden, tills du betalar av lånet genom att skriva om den.

Metaforen missbrukas ofta som ursäkt för slarv. Skilj på två saker:

| Teknisk skuld | Röra |
|---|---|
| Ett medvetet beslut: "vi tar genvägen nu och vet varför" | Ingen bestämde något, det bara blev så |
| Någon vet var skulden finns | Ingen vet var minorna ligger |
| Det finns en plan, eller i alla fall en anteckning | "Vi fixar det sen" |

Skuld kan vara ett klokt beslut. Röra är aldrig det. Hör du "det där är teknisk skuld", fråga: *vem tog lånet, och när ska det betalas?*

## När det smäller: Knight Capital

Knight Capital var en av de största aktörerna på den amerikanska aktiemarknaden. Den 1 augusti 2012 skulle ny handelskod ut på åtta servrar. Deployen gjordes för hand, och den nådde sju av dem.

Den nya koden återanvände en gammal flagga. På de sju uppdaterade servrarna betydde flaggan "använd den nya funktionen". På den åttonde servern, som fortfarande hade den gamla koden, slog samma flagga på **Power Peg**, en funktion som inte använts sedan 2003 men aldrig tagits bort. När börsen öppnade började den handla, om och om igen. Det tog 45 minuter att stoppa. Förlusten blev över 460 miljoner dollar, och bolaget räddades av investerare inom en vecka.

| I koden | I processen |
|---|---|
| Död kod som låg kvar i nio år | Manuell deploy, för hand till varje server |
| En flagga med två betydelser | Ingen kontroll att alla servrar hade samma version |
| | Ingen snabb väg att stänga av |

Inget av det här är exotiskt. Död kod, återanvända flaggor och manuella deployer finns på nästan varje arbetsplats. Skillnaden är bara vad som står på spel när det smäller.

*Källa: SEC (U.S. Securities and Exchange Commission), utredningen om Knight Capital Americas LLC, oktober 2013.*

## Frågor att fundera på

- Vilket problem i `book` är farligast för barnrabatten? Varför just det?
- Vad är skillnaden mellan teknisk skuld och röra? Ge ett exempel på var och en från ett projekt du känner till.
- Knight Capital hade kod som "inte användes". Hur vet du att kod verkligen är död?
- Hur skulle du veta att du inte har förstört något när du städar i `book`?

## Nästa steg

[Code smells](code-smells.md) ger namn åt de vanligaste problemen, så att du hittar dem snabbare.
