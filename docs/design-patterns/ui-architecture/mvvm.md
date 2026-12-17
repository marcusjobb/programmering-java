---
title: "MVVM"
description: "Model-View-ViewModel: databindning, egenskapsändringar och kommandon — diagram, mappstruktur och Java-exempel med PropertyChangeSupport."
parent: "UI-arkitektur"
nav_order: 40
---

# MVVM — ViewModel och databindning

> **Bygger på:** [MVP](mvp.md) — men låter databindningen göra synkningen som presentern skrev för hand. Modellen `Kundvagn` som används här finns i [översikten](index.md#exemplet-en-kundvagn).

## När du läst detta ska du kunna

- Förklara skillnaden mellan en ViewModel och en presenter
- Skriva en ViewModel som meddelar när en egenskap ändras
- Förklara vad ett kommando är och varför det har ett villkor

## Bakgrund och idé

MVP fungerar, men presentern blir full av tråkig kod: `vy.setNyVara("")`, `vy.visaVaror(...)`, om och om igen. Martin Fowler beskrev 2004 **Presentation Model**: lägg vyns *tillstånd* i en vanlig klass och låt något annat synka det mot skärmen. När WPF kom 2005–2006 med kraftfull **databindning** döpte John Gossman på Microsoft om idén till MVVM — Model-View-ViewModel. Databindningen gör synkningen åt dig.

```mermaid
graph LR
    V[View] <-->|databindning| VM[ViewModel]
    V -->|Kommando| VM
    VM -->|anropar| M[Model]
    M -.->|vidÄndring| VM
    VM -.->|PropertyChange| V
```

## Så läser du diagrammet

1. **Vyn** binder sina kontroller till egenskaper i **ViewModel**. Dubbelpilen betyder att bindningen går åt båda håll: skriver användaren i en textruta uppdateras egenskapen direkt.
2. Knappar binds till **kommandon** i ViewModel — ingen klicklogik i vyn.
3. ViewModel anropar **modellen** och lyssnar på dess ändringar.
4. När en egenskap i ViewModel ändras skickar den en notis, och bindningen uppdaterar alla kontroller som är kopplade till den.

Skillnaden mot MVP: **ViewModel känner inte till vyn alls** — inte ens ett interface. Den exponerar bara egenskaper och kommandon. Samma ViewModel kan visas av olika vyer och av ett enhetstest.

Java har ingen databindning i språket. I JavaFX finns den som en del av biblioteket (egna property-klasser), men grundmekanismen går att visa utan ramverk: `java.beans.PropertyChangeSupport` är samma sak som `PropertyChanged` i .NET. ViewModel nedan använder den, och ett kommando är en åtgärd plus ett villkor för när den får köras.

```java
import bok.ui.modell.Kundvagn;
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;
import java.util.List;

public class KundvagnViewModel {
    private final PropertyChangeSupport egenskaper = new PropertyChangeSupport(this);
    private final Kundvagn kundvagn;
    private String nyVara = "";
    private final Kommando läggTillKommando;

    public KundvagnViewModel(Kundvagn kundvagn) {
        this.kundvagn = kundvagn;
        kundvagn.vidÄndring(() -> {
            egenskaper.firePropertyChange("varor", null, getVaror());
            egenskaper.firePropertyChange("sammanfattning", null, getSammanfattning());
        });
        läggTillKommando = new Kommando(this::läggTill, () -> !nyVara.isBlank());
    }

    public String getNyVara() { return nyVara; }

    public void setNyVara(String ny) {
        if (nyVara.equals(ny)) return;
        String gammal = nyVara;
        nyVara = ny;
        egenskaper.firePropertyChange("nyVara", gammal, ny);
        läggTillKommando.meddelaÄndring();   // knappen blir aktiv/inaktiv
    }

    public List<String> getVaror() { return kundvagn.getVaror(); }
    public String getSammanfattning() { return "Varor i kundvagnen: " + kundvagn.getVaror().size(); }
    public Kommando getLäggTillKommando() { return läggTillKommando; }

    private void läggTill() {
        kundvagn.läggTill(nyVara.strip());
        setNyVara("");
    }

    public void addPropertyChangeListener(PropertyChangeListener l) { egenskaper.addPropertyChangeListener(l); }
}
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.BooleanSupplier;

// Ett minimalt kommando: en åtgärd och ett villkor för när den får köras
public class Kommando {
    private final Runnable åtgärd;
    private final BooleanSupplier villkor;
    private final List<Runnable> lyssnare = new ArrayList<>();

    public Kommando(Runnable åtgärd, BooleanSupplier villkor) {
        this.åtgärd = åtgärd;
        this.villkor = villkor;
    }

    public boolean kanUtföras() { return villkor.getAsBoolean(); }
    public void utför() { åtgärd.run(); }
    public void vidÄndringAvVillkor(Runnable l) { lyssnare.add(l); }
    void meddelaÄndring() { lyssnare.forEach(Runnable::run); }
}
```

ViewModel går att köra helt utan fönster. Här låtsas vi vara databindningen genom att lyssna på notiserna själva:

```java
import bok.ui.modell.Kundvagn;

public class MvvmDemo {
    public static void main(String[] args) {
        var vm = new KundvagnViewModel(new Kundvagn());
        vm.addPropertyChangeListener(e -> System.out.println("[Bindning] " + e.getPropertyName() + " ändrades"));

        System.out.println(vm.getLäggTillKommando().kanUtföras());   // false – inget varunamn
        vm.setNyVara("mjölk");
        vm.getLäggTillKommando().utför();
        System.out.println(vm.getSammanfattning());
    }
}
```

Utskrift:

```text
false
[Bindning] nyVara ändrades
[Bindning] varor ändrades
[Bindning] sammanfattning ändrades
[Bindning] nyVara ändrades
Varor i kundvagnen: 1
```

Notera att `varor` och `sammanfattning` aviseras med gammalt värde `null`: det tvingar fram en notis även om listan ser likadan ut, och det är nya värdet bindningen läser.

## Mappstruktur

En vy och en ViewModel per skärm, med matchande namn:

```text
kundvagn-mvvm/
└── src/main/java/se/exempel/kundvagn/
    ├── modell/
    │   └── Kundvagn.java
    ├── viewmodel/
    │   ├── KundvagnViewModel.java
    │   └── Kommando.java
    └── vy/
        └── KundvagnVy.java       ← bara bindningar, ingen logik
```

---

← [MVP](mvp.md) · [Komponentarkitektur](components.md) →
