---
title: "Komponentarkitektur"
description: "Komponentarkitektur: parametrar nedåt, händelser uppåt och delad state i en tjänst — med översättningstabell från React."
parent: "UI-arkitektur"
nav_order: 50
---

# Komponentarkitektur

> **Bygger på:** [MVVM](mvvm.md) — vy och ViewModel slås ihop till en komponent, och skärmen ritas om från komponentens state.

## När du läst detta ska du kunna

- Förklara hur data flödar nedåt och händelser uppåt mellan komponenter
- Dela state mellan komponenter med en delad tjänst
- Översätta begrepp mellan React och exemplets Java

## Bakgrund och idé

React (2013) och sedan flera andra bibliotek bygger UI av **komponenter**: små, självständiga bitar som har sin egen markup, sin egen state och tar emot data via parametrar. En komponent är på sätt och vis vy och ViewModel i samma enhet — och hela sidan ritas om från komponentens state när något ändras.

```mermaid
graph TB
    S[Sida: KundvagnSida] -->|konstruktor: varor| L[VaruLista]
    S -->|konstruktor: antal| I[KundvagnIkon]
    L -->|callback: vidTaBort| S
    T[(KundvagnTjänst<br/>delad state)] -.->|vidÄndring| S
```

## Så läser du diagrammet

1. Data flödar **nedåt** som parametrar (props i React). Här är det konstruktorargument.
2. Händelser flödar **uppåt** via en callback — barnet säger "användaren vill ta bort mjölk", föräldern bestämmer vad som händer.
3. State som flera komponenter längst bort från varandra behöver läggs i en **delad tjänst**. Sidan lyssnar på tjänstens `vidÄndring` (streckad pil) och ritar om sig.

| React | I exemplet nedan |
|---|---|
| Function component | Klass som implementerar `Komponent` |
| Props | Konstruktorargument |
| Callback-prop (`onRemove`) | `Consumer<String>` |
| `useState` | Fält i komponenten eller tjänsten |
| Context API | Tjänsten skickas in till dem som behöver den |
| Re-render | `rita()` anropas igen |

## State management — oftast räcker det enkla

Du behöver ingen Redux för att dela state. De vanliga valen, från enklast:

- **Lokalt state**: fält i komponenten
- **Delat state**: en tjänst med en lyssnarlista
- **Persistens**: databas, fil eller URL

Den delade tjänsten är egentligen MVC-modellen från 1979 igen — en klass som ropar ut när den ändrats. Exemplet bygger tre små komponenter utan något bibliotek; `rita()` returnerar text i stället för HTML.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

interface Komponent {
    String rita();
}

// Delad state: en vanlig klass som ropar ut när den ändrats
class KundvagnTjänst {
    private final List<String> varor = new ArrayList<>();
    private final List<Runnable> vidÄndring = new ArrayList<>();

    List<String> getVaror() { return List.copyOf(varor); }
    void vidÄndring(Runnable lyssnare) { vidÄndring.add(lyssnare); }

    void läggTill(String vara) {
        varor.add(vara);
        vidÄndring.forEach(Runnable::run);
    }

    void taBort(String vara) {
        if (varor.remove(vara)) vidÄndring.forEach(Runnable::run);
    }
}

// Data nedåt via konstruktorn, händelser uppåt via en callback
class VaruLista implements Komponent {
    private final List<String> varor;
    private final Consumer<String> vidTaBort;

    VaruLista(List<String> varor, Consumer<String> vidTaBort) {
        this.varor = varor;
        this.vidTaBort = vidTaBort;
    }

    void klickaTaBort(String vara) { vidTaBort.accept(vara); }

    @Override
    public String rita() {
        var sb = new StringBuilder();
        for (var vara : varor) sb.append("  - ").append(vara).append(" [x]\n");
        return sb.toString();
    }
}

class KundvagnIkon implements Komponent {
    private final int antal;

    KundvagnIkon(int antal) { this.antal = antal; }

    @Override public String rita() { return "[Kundvagn: " + antal + "]"; }
}

// Sidan äger sammansättningen: den bygger sina barn av tjänstens state
class KundvagnSida implements Komponent {
    private final KundvagnTjänst tjänst;

    KundvagnSida(KundvagnTjänst tjänst) { this.tjänst = tjänst; }

    VaruLista varuLista() { return new VaruLista(tjänst.getVaror(), tjänst::taBort); }

    @Override
    public String rita() {
        return new KundvagnIkon(tjänst.getVaror().size()).rita() + "\n" + varuLista().rita();
    }
}
```

```java
public class KomponentDemo {
    public static void main(String[] args) {
        var tjänst = new KundvagnTjänst();
        var sida = new KundvagnSida(tjänst);

        // Hela sidan ritas om när tjänsten ändras
        tjänst.vidÄndring(() -> System.out.print(sida.rita()));

        tjänst.läggTill("mjölk");
        tjänst.läggTill("bröd");
        sida.varuLista().klickaTaBort("mjölk");   // händelsen går uppåt, state ändras, sidan ritas om
    }
}
```

Utskrift:

```text
[Kundvagn: 1]
  - mjölk [x]
[Kundvagn: 2]
  - mjölk [x]
  - bröd [x]
[Kundvagn: 1]
  - bröd [x]
```

Läs utskriften uppifrån: varje `läggTill` ger en ny rendering av hela sidan. Sista klicket på `[x]` går uppåt som en callback till tjänsten, tjänsten ändras, och sidan ritas om utan mjölken.

## Mappstruktur

En mapp för komponenter, en för tjänster:

```text
kundvagn-komponenter/
└── src/main/java/se/exempel/kundvagn/
    ├── komponenter/
    │   ├── Komponent.java
    │   ├── KundvagnSida.java
    │   ├── VaruLista.java         ← återanvändbara komponenter
    │   └── KundvagnIkon.java
    ├── tjanster/
    │   └── KundvagnTjänst.java    ← delad state
    └── Main.java
```

---

← [MVVM](mvvm.md) · [Flux och Redux](flux-redux.md) →
