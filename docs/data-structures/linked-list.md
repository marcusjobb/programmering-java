---
title: LinkedList
description: "En LinkedList<E> är en samling noder där varje nod håller ett värde och en pekare till både nästa och föregående nod."
parent: Datastrukturer
nav_order: 140
---

# LinkedList&lt;E&gt;

En `LinkedList<E>` är en samling noder där varje nod håller ett värde och en pekare till nästa och föregående nod. Till skillnad från `ArrayList` finns inget underliggande array-block. Du kan lägga till och ta bort element i mitten utan att flytta runt data.

## TL;DR

- `LinkedList<E>` är bra när du ofta lägger till eller tar bort element mitt i samlingen, via en iterator.
- Slumpmässig åtkomst (`minList.get(5)`) är långsam: `O(n)`. Välj `ArrayList<E>` om du indexerar ofta.
- Javas `LinkedList<E>` är dubbel-länkad. Den implementerar både `List<E>` och `Deque<E>`.

---

## Hur den är uppbyggd

```text
[HEAD] → [Prev | Data | Next] ⇄ [Prev | Data | Next] ⇄ … ⇄ [Prev | Data | null]
```

En enkel-länkad lista pekar bara framåt. Javas variant är dubbel-länkad och kan traverseras i båda riktningar. Noderna är interna: du får aldrig en nodreferens i handen, bara värdena och en iterator.

---

## Komplexitet

| Operation                         | LinkedList&lt;E&gt; | ArrayList&lt;E&gt;     |
|-----------------------------------|---------------------|------------------------|
| Lägg till i början/slutet         | `O(1)`              | `O(1)` (bara slutet)   |
| Lägg till i mitten (med iterator) | `O(1)`              | `O(n)`                 |
| Borttag (med iterator)            | `O(1)`              | `O(n)`                 |
| Hitta via index                   | `O(n)`              | `O(1)`                 |
| Iteration                         | `O(n)`              | `O(n)`                 |

`O(1)` vid insättning gäller bara när du redan står på rätt plats med en iterator. Att *hitta* platsen kostar `O(n)`. Anropar du `add(index, värde)` får du alltså också `O(n)`, för listan måste räkna sig fram till indexet.

---

## Exempel: använda LinkedList&lt;E&gt;

```java
var todo = new LinkedList<String>();

todo.addLast("Koka kaffe");
todo.addLast("Skriva kod");
todo.addLast("Pusha till GitHub");

// Lägg in något på plats 1
todo.add(1, "Sätta på spellistan");

// Ta bort ett värde
todo.remove("Skriva kod");

for (var task : todo) {
    System.out.println(task);
}

System.out.println(todo.getFirst() + " / " + todo.getLast());
```

### Utskrift

```
Koka kaffe
Sätta på spellistan
Pusha till GitHub
Koka kaffe / Pusha till GitHub
```

I C# får du tillbaka en nodreferens och kan sätta in något direkt före den. I Java är det `ListIterator` som är din "nod":

```java
var it = todo.listIterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.startsWith("Sätta")) {
        it.remove();
        it.add("Sätta på spellistan (hög volym)");
    }
}
System.out.println(todo);
// [Koka kaffe, Sätta på spellistan (hög volym), Pusha till GitHub]

var cur = todo.listIterator(todo.size());
while (cur.hasPrevious())
    System.out.println("bakåt: " + cur.previous());
```

`remove` och `add` på iteratorn kostar `O(1)`, och `hasPrevious`/`previous` låter dig gå baklänges.

---

## Bygg en egen nod

```java
class Node<T> {
    T value;
    Node<T> next;

    Node(T value) {
        this.value = value;
    }
}

class SinglyLinkedList<T> {
    private Node<T> head;

    Node<T> getHead() {
        return head;
    }

    void addFirst(T value) {
        var node = new Node<>(value);
        node.next = head;
        head = node;
    }

    void removeFirst() {
        if (head != null)
            head = head.next;
    }
}
```

Lägg in 3, 2 och 1 med `addFirst`, ta bort första, och gå igenom listan:

```java
var l = new SinglyLinkedList<Integer>();
l.addFirst(3); l.addFirst(2); l.addFirst(1);
l.removeFirst();
for (var n = l.getHead(); n != null; n = n.next)
    System.out.println(n.value);
// 2
// 3
```

En egen implementation ger förståelse för pekare och vad som händer under huven.

---

## När ska du använda LinkedList?

Välj `LinkedList<E>` när du:
- Bygger undo/redo där du rör dig framåt och bakåt i historiken.
- Ofta lägger till eller tar bort element mitt i samlingen med en iterator.
- Vill ha en kö eller stack med `null`-värden (`ArrayDeque` tillåter inte `null`).

Välj `ArrayList<E>` när du:
- Läser ofta via index.
- Förändrar samlingen sällan men itererar ofta.
- Inte är säker. I praktiken är `ArrayList` nästan alltid snabbare, även för insättningar, eftersom den ligger sammanhängande i minnet och processorns cache gillar det.

Behöver du bara en kö eller stack, välj `ArrayDeque`. Se [Stack och Queue](stack-queue.md).

---

Tänk skattjakt: varje lapp säger bara var nästa lapp ligger.

## Vanliga misstag

- **Tappa noder**: vid dubbel-länkning i en egen implementation måste du uppdatera både `next` och `prev`, annars skapar du noder som aldrig nås.
- **Ta bort under iteration**: `todo.remove(s)` inuti en `for-each` kastar `ConcurrentModificationException`. Använd `iterator.remove()` eller `todo.removeIf(...)`.
- **Indexering**: `get(i)` finns, men kostar `O(n)`. Behöver du det ofta är det fel struktur.

```java
try {
    for (var s : todo) if (s.startsWith("Koka")) todo.remove(s);
} catch (ConcurrentModificationException e) {
    System.out.println("CME");
}
todo.removeIf(s -> s.startsWith("Koka"));   // det här funkar
```

---

## Kombinera med Map

Den klassiska LRU-cachen (least recently used) kombinerar en hashtabell med en länkad lista. I Java finns kombinationen färdig som `LinkedHashMap`:

```java
// true = ordna på senaste åtkomst
var lru = new LinkedHashMap<String, Integer>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Integer> eldest) {
        return size() > 2;
    }
};

lru.put("a", 1);
lru.put("b", 2);
lru.get("a");        // a används, b är nu äldst
lru.put("c", 3);     // b åker ut
System.out.println(lru.keySet());   // [a, c]
```

---

## Övningar

1. Implementera `moveToFront` för din `SinglyLinkedList<T>`: flytta det element som har ett visst värde till listans början.
2. Bygg en musikspellista med `ListIterator` där du kan stega framåt och bakåt utan att tappa nuvarande position.
3. Implementera en egen LRU-cache med `LinkedList<K>` och `HashMap<K, V>`, och jämför med `LinkedHashMap`-versionen.
