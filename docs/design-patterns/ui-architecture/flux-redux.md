---
title: "Flux och Redux"
description: "Flux och Redux: enkelriktat dataflöde, en central store och rena reducers — byggt för hand i Java. När är det värt det?"
parent: "UI-arkitektur"
nav_order: 60
---

# Flux och Redux

> **Bygger på:** [komponentarkitektur](components.md) — men när många delar ändrar samma state blir det svårt att veta *varför* skärmen visar det den visar.

## När du läst detta ska du kunna

- Förklara enkelriktat dataflöde och varför det infördes
- Skriva en reducer som en ren funktion
- Avgöra när en delad tjänst räcker och när en store lönar sig

## Bakgrund och idé

Facebook hade ett problem 2014: i stora appar med MVC/MVVM-liknande modeller kunde modell A uppdatera vy B som uppdaterade modell C som uppdaterade vy A… Ingen kunde längre svara på frågan *varför visar skärmen det här?* (Det klassiska exemplet var notisräknaren för chatten som visade fel siffra.) Svaret blev **Flux**: data får bara flöda i **en riktning**.

```mermaid
graph LR
    V[View] -->|användarhändelse| A[Action]
    A --> D[Dispatcher]
    D --> S[Store]
    S -->|ritar om| V
```

## Så läser du Flux-diagrammet

Vyn får aldrig ändra state direkt. Den skapar en **Action** — ett litet objekt som beskriver vad som hände ("LäggTillVara: mjölk"). **Dispatchern** skickar actionen till alla **stores**, som uppdaterar sig och meddelar vyn. Pilarna går i en cirkel, aldrig baklänges.

Redux (Dan Abramov och Andrew Clark, 2015) förenklade Flux, inspirerat av Elm:

```mermaid
graph LR
    V[View] -->|dispatch| A[Action]
    A --> MW[Middleware]
    MW --> R[Reducer]
    R -->|ny state| S[Store]
    S -->|select| V
```

## Så läser du Redux-diagrammet

1. Det finns **en enda store** — en enda källa till sanning för hela appen.
2. Vyn **dispatchar** en action.
3. **Middleware** får se actionen först. Här bor allt som har sidoeffekter: HTTP-anrop, loggning, timers.
4. **Reducern** är en *ren funktion*: `(gammal state, action) → ny state`. Den ändrar aldrig något, den skapar ett nytt state-objekt.
5. Storen byter till den nya staten och vyn **selectar** (väljer ut) den del den behöver och ritar om.

Eftersom state aldrig muteras och varje ändring är en action kan du logga varje action och "spola tillbaka" appen — det kallas *time-travel debugging*.

Så här ser mekanismen ut utan något bibliotek. Lägg märke till att `Kundvagn`-klassen med sina lyssnare inte används längre — state är nu en **oföränderlig record**, och actions är ett `sealed interface` så att reducerns `switch` måste hantera alla.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.BiFunction;
import java.util.function.Consumer;

// State: oföränderligt. Ändras aldrig – ersätts.
record KundvagnState(List<String> varor) {
    static final KundvagnState TOM = new KundvagnState(List.of());

    KundvagnState {
        varor = List.copyOf(varor);
    }

    KundvagnState medVara(String vara) {
        var ny = new ArrayList<>(varor);
        ny.add(vara);
        return new KundvagnState(ny);
    }

    KundvagnState utanVara(String vara) {
        var ny = new ArrayList<>(varor);
        ny.remove(vara);
        return new KundvagnState(ny);
    }
}

// Actions: beskriver VAD som hände, inte hur state ska ändras
sealed interface KundvagnAction permits LäggTillVara, TaBortVara { }
record LäggTillVara(String vara) implements KundvagnAction { }
record TaBortVara(String vara) implements KundvagnAction { }

// Reducer: ren funktion (state, action) → ny state
final class KundvagnReducer {
    static KundvagnState reduce(KundvagnState state, KundvagnAction action) {
        return switch (action) {
            case LäggTillVara a -> state.medVara(a.vara());
            case TaBortVara a -> state.utanVara(a.vara());
        };
    }
}

// Store: håller nuvarande state och är den ENDA som byter ut den
class Store<S, A> {
    private S state;
    private final BiFunction<S, A, S> reducer;
    private final List<Consumer<S>> lyssnare = new ArrayList<>();

    Store(S start, BiFunction<S, A, S> reducer) {
        this.state = start;
        this.reducer = reducer;
    }

    S getState() { return state; }
    void vidÄndring(Consumer<S> l) { lyssnare.add(l); }

    void dispatch(A action) {
        state = reducer.apply(state, action);
        lyssnare.forEach(l -> l.accept(state));
    }
}
```

```java
public class FluxDemo {
    public static void main(String[] args) {
        var store = new Store<KundvagnState, KundvagnAction>(KundvagnState.TOM, KundvagnReducer::reduce);
        store.vidÄndring(s -> System.out.println("[Vy] " + String.join(", ", s.varor())));

        var föreÄndring = store.getState();
        store.dispatch(new LäggTillVara("mjölk"));
        store.dispatch(new LäggTillVara("bröd"));
        store.dispatch(new TaBortVara("mjölk"));

        System.out.println("Gamla staten är orörd: " + föreÄndring.varor().size() + " varor");
    }
}
```

Utskrift:

```text
[Vy] mjölk
[Vy] mjölk, bröd
[Vy] bröd
Gamla staten är orörd: 0 varor
```

`List.copyOf` i recordens konstruktor ger en oföränderlig lista, så `föreÄndring` kan aldrig påverkas av senare actions — det är vad sista raden bevisar.

## Behöver du en store?

Ofta inte. Mängden kod ovan jämfört med den delade tjänsten på [förra sidan](components.md#state-management--oftast-räcker-det-enkla) säger det mesta. En store lönar sig när många komponenter läser och ändrar samma state, när du behöver kunna spåra *varför* state ändrades, eller när teamet redan kan Redux.

## I React-världen efter Redux

Redux kritiserades för mycket boilerplate, och React-världen har gått vidare till enklare bibliotek. Bra att känna till namnen:

| Bibliotek | År | Idé | Komplexitet | Status 2026 |
|---|---|---|---|---|
| Flux | 2014 | Dispatcher + flera stores | Medel | Historisk |
| Redux | 2015 | En store, rena reducers | Hög | Legacy / stora kodbaser |
| Recoil | 2020 | Atoms + selectors för härledd state | Medel | Stabil |
| Zustand | 2019 | Minimal store via hooks, ingen Provider | Låg | Populärt val |
| Jotai | 2021 | Atoms — minsta möjliga state-enheter | Låg | Växer snabbt |

---

← [Komponentarkitektur](components.md) · [MVU](mvu.md) →
