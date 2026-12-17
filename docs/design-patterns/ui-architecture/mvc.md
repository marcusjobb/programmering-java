---
title: "MVC"
description: "Klassisk MVC från Smalltalk 1979: Model, View och Controller, och varför modellen aldrig känner till vyn — med diagram, mappstruktur och Java-exempel."
parent: "UI-arkitektur"
nav_order: 10
---

# MVC — Smalltalk 1979

> Här börjar allt. Modellen `Kundvagn` som används här finns i [översikten](index.md#exemplet-en-kundvagn).

## När du läst detta ska du kunna

- Förklara de tre rollerna i klassisk MVC och vem som pratar med vem
- Förklara varför modellen inte känner till vyn
- Känna igen Observer-mönstret i MVC

## Bakgrund och idé

Trygve Reenskaug formulerade MVC på Xerox PARC 1979 för Smalltalk. Problemet han löste: grafiska gränssnitt var nytt, och koden för *att rita* blandades med koden för *att reagera på musen* och *datan själv*. Lösningen blev tre roller med var sitt ansvar.

```mermaid
graph LR
    U((Användare)) -->|tangent / mus| C[Controller]
    C -->|anropar metod| M[Model]
    M -.->|lyssnare: vidÄndring| V[View]
    V -->|läser data| M
    V -->|ritar| U
```

## Så läser du diagrammet

1. Användaren trycker på en tangent. Det är **Controllern** som tar emot input — inte vyn.
2. Controllern översätter input till ett anrop på **Modellen** (`läggTill`, `taBort`). Controllern har ingen egen data.
3. Modellen ändrar sig själv och ropar ut att något hänt (streckad pil = "jag säger bara till, jag vet inte vem som lyssnar").
4. **Vyn** prenumererar, läser den nya datan direkt från modellen och ritar om sig.

Det viktiga: modellen känner inte till vyn. Du kan ha tre vyer av samma modell (en lista, en summa, en ikon) och alla uppdateras automatiskt.

```java
import bok.ui.modell.Kundvagn;

// Vyn prenumererar på modellen och ritar om sig när den ändras
class KundvagnVy {
    KundvagnVy(Kundvagn modell) {
        modell.vidÄndring(() -> System.out.println(
                "[Vy] Antal: " + modell.getVaror().size() + " – " + String.join(", ", modell.getVaror())));
    }
}

// Controllern översätter användarens input till anrop på modellen
class KundvagnController {
    private final Kundvagn modell;

    KundvagnController(Kundvagn modell) { this.modell = modell; }

    void hanteraKommando(String rad) {
        // "+mjölk" lägger till, "-mjölk" tar bort
        if (rad.startsWith("+")) modell.läggTill(rad.substring(1));
        else if (rad.startsWith("-")) modell.taBort(rad.substring(1));
    }
}
```

```java
import bok.ui.modell.Kundvagn;

public class MvcDemo {
    public static void main(String[] args) {
        var modell = new Kundvagn();
        var vy = new KundvagnVy(modell);
        var controller = new KundvagnController(modell);

        for (var kommando : new String[] {"+mjölk", "+bröd", "-mjölk"}) {
            controller.hanteraKommando(kommando);
        }
    }
}
```

Utskrift:

```text
[Vy] Antal: 1 – mjölk
[Vy] Antal: 2 – mjölk, bröd
[Vy] Antal: 1 – bröd
```

## Mappstruktur

I en liten konsolapp räcker det med ett paket per roll:

```text
kundvagn-mvc/
└── src/main/java/se/exempel/kundvagn/
    ├── modell/
    │   └── Kundvagn.java
    ├── vy/
    │   └── KundvagnVy.java
    ├── controller/
    │   └── KundvagnController.java
    └── Main.java              ← kopplar ihop de tre
```

---

[Översikt](index.md) · [MVP](mvp.md) →
