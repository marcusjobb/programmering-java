---
title: GoF-mönster
description: "GoF står för Gang of Four, författarna till boken Design Patterns från 1994. Den katalogiserade 23 återkommande lösningar på designproblem och gav dem namn."
parent: Designmönster
nav_order: 40
has_children: true
---

# GoF-mönster

"GoF" står för **Gang of Four**: Erich Gamma, Richard Helm, Ralph Johnson och John Vlissides, författarna till boken *Design Patterns: Elements of Reusable Object-Oriented Software* (1994). Boken katalogiserade 23 återkommande lösningar på designproblem och gav dem namn. Det är ett gemensamt språk som utvecklare fortfarande använder, över 30 år senare.

Mönstren delas in i tre kategorier, efter vilket problem de löser:

| Kategori | Löser problemet | Exempel |
|---|---|---|
| **Skapande (Creational)** | Hur objekt skapas | Factory Method, Builder, Singleton |
| **Struktur (Structural)** | Hur objekt sätts ihop | Adapter, Decorator, Facade |
| **Beteende (Behavioral)** | Hur objekt kommunicerar | Observer, Strategy, State |

Den här boken går igenom alla 23. Många av mönstren dyker upp igen som "inbyggt i Java": klassbiblioteket är i grunden en stor samling av just de här mönstren, färdigimplementerade.

## Om kodexemplen

Varje sida har ett litet, körbart exempel. För att hålla dem korta ligger typerna för ett mönster i samma fil, som package-private klasser, interface och `record`. I ett riktigt projekt ger du varje publik typ en egen fil, se [Clean Code](../../clean-code/index.md).
