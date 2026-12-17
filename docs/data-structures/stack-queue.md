---
title: Stack och Queue
description: "Stack och Queue är specialiserade samlingar med en enkel regel: du kan bara lägga till och ta bort element på ett bestämt ställe. I Java gör Deque båda jobben."
parent: Datastrukturer
nav_order: 160
---

# Stack och Queue

Stack och Queue är specialiserade samlingar med en enkel regel: du kan bara lägga till och ta bort element på ett bestämt ställe. Regeln är det som gör dem användbara. I Java sköter gränssnittet `Deque<E>` (uttalas "deck", double-ended queue) båda, och standardvalet är `ArrayDeque<E>`.

## TL;DR

- Stack = LIFO. Sist in, först ut. Tänk tallrikar i en stapel. Använd `Deque` med `push`, `pop` och `peek`.
- Queue = FIFO. Först in, först ut. Tänk en vanlig kö. Använd `Queue`/`Deque` med `offer`, `poll` och `peek`.
- Båda ger `O(1)` för add/remove. Sökning (`contains`) kostar `O(n)`.
- Klassen `java.util.Stack` är gammal och bör inte användas i ny kod.

---

## Stack: LIFO

Det sista som lades på stapeln tas bort först.

```java
Deque<String> history = new ArrayDeque<>();

history.push("Öppnade fil");
history.push("Skrev text");
history.push("Formaterade");

history.peek();  // "Formaterade": kika utan att ta bort
history.pop();   // "Formaterade": tas bort och returneras
history.pop();   // "Skrev text"
System.out.println(history);   // [Öppnade fil]
```

Typen på variabeln är `Deque<String>`, inte `ArrayDeque<String>`. Det är samma tanke som i [Gränssnitt mot konkret typ](interface-vs-concrete-type.md).

### Viktiga metoder

```java
var stack = new ArrayDeque<Integer>();
stack.push(10);
stack.push(20);

stack.peek();        // 20: returnerar null om tom
stack.pop();         // 20: kastar NoSuchElementException om tom
stack.contains(10);  // true: O(n)
stack.size();        // 1
stack.clear();
```

`push` lägger elementet först i kön, så `println(stack)` visar toppen längst till vänster: `[20, 10]`. Tomt läge hanteras så här:

```java
new ArrayDeque<Integer>().peek();  // null
new ArrayDeque<Integer>().poll();  // null
new ArrayDeque<Integer>().pop();   // NoSuchElementException
new ArrayDeque<Integer>().push(null);  // NullPointerException: null är inte tillåtet
```

Vill du vara säker använder du `peek()` eller `poll()` och kontrollerar `null`, eller `isEmpty()` först.

### Varför inte `Stack`?

Det finns en klass `java.util.Stack<E>` med `push`, `pop` och `peek`. Den ärver från `Vector`, är synkroniserad (onödigt långsam) och släpper in `get(i)` och `add(i, x)` som bryter mot stackens regel. Dokumentationen rekommenderar `Deque` i stället. Du kommer ändå att se den i gammal kod:

```java
var legacy = new Stack<Integer>();
legacy.push(1);
legacy.push(2);
System.out.println(legacy + " " + legacy.pop());   // [1, 2] 2
```

Notera ordningen: här skrivs botten först, tvärtemot `ArrayDeque`.

### Undo/redo

Stack är standardvalet för undo-funktionalitet:

```java
interface Command {
    void execute();
    void undo();
}

Deque<Command> undo = new ArrayDeque<>();
Deque<Command> redo = new ArrayDeque<>();

void run(Command cmd) {
    cmd.execute();
    undo.push(cmd);
    redo.clear();   // ny action rensar redo
}

void undo() {
    Command cmd = undo.poll();
    if (cmd != null) {
        cmd.undo();
        redo.push(cmd);
    }
}

void redo() {
    Command cmd = redo.poll();
    if (cmd != null) {
        cmd.execute();
        undo.push(cmd);
    }
}
```

### Parenteser-matchning

```java
static boolean isBalanced(String expression) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : expression.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else if (c == ')' || c == ']' || c == '}') {
            Character open = stack.poll();
            if (open == null || !isPair(open, c)) return false;
        }
    }
    return stack.isEmpty();
}

static boolean isPair(char open, char close) {
    return (open == '(' && close == ')')
        || (open == '[' && close == ']')
        || (open == '{' && close == '}');
}
```

`isBalanced("{[()]}")` ger `true`, medan `isBalanced("{[(])}")` och `isBalanced("((")` ger `false`.

---

## Queue: FIFO

Det som lades in först tas också ut först.

```java
Queue<String> ko = new ArrayDeque<>();

ko.add("Pelle");
ko.offer("Kalle");
ko.offer("Sara");

ko.peek();   // "Pelle": kika utan att ta bort
ko.poll();   // "Pelle": tas bort och returneras
ko.poll();   // "Kalle"
System.out.println(ko);   // [Sara]
```

### Två sorters metoder

`Queue` har två uppsättningar metoder för samma sak. Skillnaden är vad som händer när det går fel:

| Åtgärd | Kastar undantag | Returnerar särskilt värde |
|--------|-----------------|---------------------------|
| Lägg till | `add(e)` | `offer(e)` |
| Ta bort | `remove()` | `poll()` (null om tom) |
| Kika | `element()` | `peek()` (null om tom) |

```java
new ArrayDeque<String>().remove();   // NoSuchElementException
new LinkedList<String>().poll();     // null
```

För `ArrayDeque` spelar `add` och `offer` ingen roll, för den har ingen gräns. De skiljer bara för köer med fast storlek.

### Jobbschemaläggning

```java
Queue<String> jobs = new LinkedList<>(List.of("Backup", "Skicka e-post", "Generera rapport"));

String job;
while ((job = jobs.poll()) != null) {
    System.out.println("Bearbetar: " + job);
}
```

```
Bearbetar: Backup
Bearbetar: Skicka e-post
Bearbetar: Generera rapport
```

### Bredden-först-sökning (BFS)

Queue är standardvalet för BFS i träd och grafer:

```java
record Tree(String value, List<Tree> children) {}

static void bfs(Tree root) {
    Queue<Tree> ko = new ArrayDeque<>();
    ko.add(root);

    while (!ko.isEmpty()) {
        Tree nod = ko.poll();
        System.out.print(nod.value() + " ");
        ko.addAll(nod.children());
    }
}
```

För ett träd med `rot → a → a1` och `rot → b` blir utskriften `rot a b a1`.

---

## Deque: båda ändarna

Eftersom `Deque` är en kö med två ändar kan du lägga till och ta bort på båda sidor:

```java
Deque<Integer> dq = new ArrayDeque<>();
dq.addFirst(1);
dq.addLast(2);
dq.offerFirst(0);
System.out.println(dq + " " + dq.pollLast());   // [0, 1, 2] 2
```

`push` är samma sak som `addFirst`, `pop` samma sak som `removeFirst`, och `offer` samma som `addLast`. Det är därför en `ArrayDeque` fungerar både som stack och kö.

Behöver du en kö där minsta (eller högsta) värdet alltid kommer ut först finns `PriorityQueue`. Det är en prioritetskö, inte en FIFO.

---

## Stack vs Queue: när vilket?

| Situation                                 | Välj       |
|-------------------------------------------|------------|
| Undo/redo                                 | Stack      |
| Parenteser, uttryckseval, backtracking    | Stack      |
| Webbläsarhistorik (bakåtknapp)            | Stack      |
| Jobbschemaläggning, printköer             | Queue      |
| Bredden-först-sökning (BFS)               | Queue      |
| Buffert för strömmande data               | Queue      |

---

Stacken är tallrikshögen i skåpet, kön är kön på ICA. Tränger du dig i den ena blir det dålig stämning.

## Vanliga misstag

- **Anropa `pop`/`remove` på en tom samling**: kastar `NoSuchElementException`. Använd `poll`/`peek` och kontrollera `null` när du inte är säker.
- **Stoppa in `null`**: `ArrayDeque` tillåter det inte och kastar `NullPointerException`. Det betyder också att `null` från `poll` alltid betyder "tomt".
- **Använda `Stack` i ny kod**: välj `ArrayDeque`.
- **Modifiera samlingen under iteration**: kan kasta `ConcurrentModificationException`. Kopiera till en lista om du behöver iterera och ändra.

---

## Övningar

1. Implementera en miniräknare som evaluerar ett postfix-uttryck (`3 4 + 2 *`) med hjälp av en `Deque` som stack.
2. Bygg en enkel uppgiftsschemaläggare med `Queue`: lägg till jobb, bearbeta ett i taget, skriv ut statusen.
3. Kontrollera om en sträng är ett palindrom med hjälp av både stack och kö.
