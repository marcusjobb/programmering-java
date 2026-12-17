---
title: Grafer och BFS
description: "Grafer, BFS och kortaste-väg-problemet i Java"
author: Marcus Ackre Medina
author_github: marcusjobb
author_url: "https://www.linkedin.com/in/marcusmedina/"
school: Nion Education
parent: Algoritmer
nav_order: 30
---
# Grafer och BFS

En graf är en datastruktur av **noder** (punkter) och **kanter** (förbindelser). Till skillnad från listor och träd kan kanter peka åt valfritt håll — och en nod kan ha hur många grannar som helst.

Grafer modellerar saker som: vägnät, routernätverk, sociala kontakter, beroenden i ett byggsystem.

> Analogin som fick mig att förstå BFS: [Svamp-metoden](https://marcusmedina.pro/sv/junior-tips/svamp-metoden/) på marcusmedina.pro

## När du läst detta ska du kunna

- Representera en graf som en `Map<String, List<String>>`
- Förklara hur BFS (bredd-först-sökning) fungerar
- Skriva BFS i Java för att hitta kortaste vägen
- Sätta BFS i relation till Dijkstras algoritm

## Representera en graf i Java

```java
// Riktad graf: varje nod har en lista av grannar
Map<String, List<String>> graph = Map.of(
    "A", List.of("B", "C"),
    "B", List.of("D"),
    "C", List.of("D", "E"),
    "D", List.of("F"),
    "E", List.of("F"),
    "F", List.of()
);
```

```
A → B → D ↘
  ↘ C → D   F
      ↘ E ↗
```

## BFS — bredd-först-sökning

BFS utforskar noder i "ringar" utåt från startnoden — alla grannar på avstånd 1, sedan avstånd 2, och så vidare.

Det gör att den **alltid hittar kortaste vägen** (mätt i antal kanter) när den för första gången når en nod.

```java
static List<String> findShortestPath(Map<String, List<String>> graph, String start, String goal) {
    Set<String> visited = new HashSet<>(Set.of(start));
    Deque<List<String>> queue = new ArrayDeque<>();
    queue.add(List.of(start));

    while (!queue.isEmpty()) {
        List<String> path = queue.poll();
        String current = path.get(path.size() - 1);

        if (current.equals(goal)) {
            return path;
        }

        for (String neighbour : graph.getOrDefault(current, List.of())) {
            if (visited.add(neighbour)) {   // add returnerar false om redan besökt
                List<String> newPath = new ArrayList<>(path);
                newPath.add(neighbour);     // ny väg med grannen tillagd
                queue.add(newPath);
            }
        }
    }

    return null;   // ingen väg hittades
}
```

```java
List<String> shortestPath = findShortestPath(graph, "A", "F");
System.out.println(String.join(" → ", shortestPath));
// A → B → D → F
```

Går det ingen väg, till exempel från `F` till `A` i den riktade grafen, returnerar metoden `null`. Det måste den som anropar ta hand om.

### Varför Queue?

`Queue` (här `ArrayDeque`, se [Stack och Queue](../data-structures/stack-queue.md)) ger FIFO-ordning (First In, First Out). Det är det som gör att vi utforskar nivå för nivå — alla vägar av längd 1 är klara innan vi tittar på längd 2.

```
Iteration 1: kö = [ [A,B], [A,C] ]
Iteration 2: kö = [ [A,C], [A,B,D] ]
Iteration 3: kö = [ [A,B,D], [A,C,D], [A,C,E] ]
...
```

### Svampanalogin

Tänk på BFS som svampens mycel: det skickar ut trådar (vägar) i alla riktningar. Varje tråd som träffar en återvändsgränd dör — men den som hittar maten (målet) är per definition den kortaste vägen.

## Från BFS till Dijkstra

BFS räknar kanter (hopp). Det fungerar bra när alla kanter är lika "dyra".

Dijkstras algoritm gör samma sak men med **vikter** — varje kant har en kostnad (avstånd, tid, bränsle). Istället för `Queue` används en `PriorityQueue` som alltid processar den billigaste vägen härnäst. Här är en kort version som bara räknar ut kostnaden; [Dijkstras algoritm](dijkstra.md) går igenom den ordentligt.

```java
record Edge(String to, int cost) {}
record Entry(String node, int distance) {}

// Viktad graf — (granne, kostnad)
Map<String, List<Edge>> weightedGraph = Map.of(
    "A", List.of(new Edge("B", 1), new Edge("C", 4)),
    "B", List.of(new Edge("D", 2)),
    "C", List.of(new Edge("D", 1), new Edge("E", 3)),
    "D", List.of(new Edge("F", 5)),
    "E", List.of(new Edge("F", 1)),
    "F", List.of()
);

static int dijkstra(Map<String, List<Edge>> graph, String start, String goal) {
    Map<String, Integer> distance = new HashMap<>();
    PriorityQueue<Entry> pq = new PriorityQueue<>(Comparator.comparingInt(Entry::distance));

    distance.put(start, 0);
    pq.add(new Entry(start, 0));

    while (!pq.isEmpty()) {
        Entry current = pq.poll();

        if (current.node().equals(goal)) {
            return current.distance();
        }
        if (current.distance() > distance.get(current.node())) {
            continue;   // gammal post, vi har redan hittat en kortare väg hit
        }

        for (Edge edge : graph.getOrDefault(current.node(), List.of())) {
            int newDistance = current.distance() + edge.cost();
            Integer old = distance.get(edge.to());
            if (old == null || newDistance < old) {
                distance.put(edge.to(), newDistance);
                pq.add(new Entry(edge.to(), newDistance));
            }
        }
    }

    return -1;   // ingen väg
}
```

`PriorityQueue` i Java kan inte köa ett element tillsammans med en separat prioritet, så vi lägger avståndet i en liten `record` och ger kön en `Comparator` som jämför på det.

```java
System.out.println(dijkstra(weightedGraph, "A", "F"));
// 8  (A→B→D→F: 1+2+5 = 8, och A→C→E→F: 4+3+1 = 8 — lika!)
```

## Visualisera innan du kodar

Det viktigaste rådet för graf-algoritmer: rita grafen **innan du skriver en rad kod**.

```
Fråga dig:
1. Vad är noderna?      (routrar, städer, uppgifter...)
2. Vad är kanterna?     (kablar, vägar, beroenden...)
3. Har kanterna riktning? Har de vikt?
4. Vad är start och mål?
```

Det tar fem minuter. Det sparar timmar av debugging.

Fastnar du så rita. Prickar och streck på en servett räcker långt.

## TL;DR

| Algoritm | Datastruktur | Hittar | Kanter |
|----------|-------------|--------|--------|
| BFS | `Queue` (`ArrayDeque`) | Kortaste i hopp | Oviktade |
| Dijkstra | `PriorityQueue` | Kortaste i kostnad | Viktade |

```java
// BFS i korthet
Deque<List<String>> queue = new ArrayDeque<>();
queue.add(List.of(start));

while (!queue.isEmpty()) {
    List<String> path = queue.poll();
    String node = path.get(path.size() - 1);

    if (node.equals(goal)) return path;

    for (String neighbour : graph.get(node)) {
        if (visited.add(neighbour)) {
            List<String> newPath = new ArrayList<>(path);
            newPath.add(neighbour);
            queue.add(newPath);
        }
    }
}
```

Grafer är överallt — städernas vägnät, paketens väg genom internet, dina kollegors LinkedIn-nätverk. BFS är din första nyckel till att navigera dem.
