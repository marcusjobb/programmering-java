---
title: Dijkstras algoritm
description: "Dijkstras algoritm hittar den kortaste vägen från en startpunkt till alla andra punkter i ett nätverk med viktade kanter, och ligger bakom bland annat kartor och GPS."
parent: Algoritmer
nav_order: 40
---

# Dijkstras algoritm

Hur hittar Google Maps den snabbaste vägen mellan två adresser, av miljontals möjliga vägar? Dijkstras algoritm (uppkallad efter Edsger Dijkstra, 1956) är grundstenen — den hittar den kortaste vägen från en startpunkt till alla andra punkter i ett nätverk med viktade kanter (t.ex. vägsträckor med olika längd).

## När du läst detta ska du kunna

- Förklara idén bakom Dijkstras algoritm
- Modellera ett nätverk som en graf i Java
- Implementera algoritmen med en prioritetskö

## Grundidén

Algoritmen jobbar girigt: utgå från startnoden, besök alltid den obesökta noden med lägst känt avstånd, uppdatera avstånden till dess grannar om en kortare väg hittas via den, upprepa tills alla noder besökts (eller målet nåtts).

```
     4
  A ---- B
  |    / |
 1|  2/  |5
  |  /   |
  C ---- D
     3
```

Kortaste vägen A → D är inte nödvändigtvis A→B→D (4+5=9) — algoritmen upptäcker att A→C→D (1+3=4) är billigare, genom att alltid utforska den för närvarande billigaste vägen härnäst.

## Implementation

```java
record Edge(String neighbour, int weight) {}
record QueueEntry(String node, int distance) {}

public class Graph {
    private final Map<String, List<Edge>> edges = new HashMap<>();

    public void addEdge(String from, String to, int weight) {
        edges.computeIfAbsent(from, k -> new ArrayList<>()).add(new Edge(to, weight));
        edges.computeIfAbsent(to, k -> new ArrayList<>()).add(new Edge(from, weight)); // oriktad graf — kanten gäller åt båda hållen
    }

    public Map<String, Integer> shortestPaths(String start) {
        Map<String, Integer> distance = new HashMap<>();
        for (String node : edges.keySet()) {
            distance.put(node, Integer.MAX_VALUE);
        }
        distance.put(start, 0);

        PriorityQueue<QueueEntry> queue =
            new PriorityQueue<>(Comparator.comparingInt(QueueEntry::distance));
        queue.add(new QueueEntry(start, 0));

        Set<String> visited = new HashSet<>();

        while (!queue.isEmpty()) {
            String current = queue.poll().node();
            if (!visited.add(current)) continue;   // redan besökt — hoppa över

            for (Edge edge : edges.get(current)) {
                int newDistance = distance.get(current) + edge.weight();
                if (newDistance < distance.get(edge.neighbour())) {
                    distance.put(edge.neighbour(), newDistance);
                    queue.add(new QueueEntry(edge.neighbour(), newDistance));
                }
            }
        }

        return distance;
    }
}
```

```java
Graph graph = new Graph();
graph.addEdge("A", "B", 4);
graph.addEdge("A", "C", 1);
graph.addEdge("B", "D", 5);
graph.addEdge("C", "B", 2);
graph.addEdge("C", "D", 3);

Map<String, Integer> distance = graph.shortestPaths("A");
System.out.println(distance.get("D"));   // 4 — via A→C→D, inte A→B→D (som hade gett 9)
```

Alla avstånd från A: `{A=0, B=3, C=1, D=4}`. Lägg märke till B: direktkanten kostar 4, men omvägen över C kostar 1+2 = 3.

`PriorityQueue<E>` (finns i `java.util` sedan Java 5) plockar alltid ut elementet som är minst enligt sin `Comparator` (här: kortast avstånd) härnäst — exakt det Dijkstras algoritm behöver för att alltid utforska den billigaste vägen först. Eftersom Javas kö inte har en separat prioritet-parameter packar vi nod och avstånd i en `record`, se [Record i Java](../data-structures/records.md).

## Var det används

| Domän | Användning |
|---|---|
| Kartor/GPS | Kortaste eller snabbaste väg mellan adresser |
| Nätverksrouting | Hitta effektivaste vägen för datapaket |
| Spel | Pathfinding för AI-karaktärer på en spelkarta |
| Logistik | Optimera leveransrutter |

## Begränsning

Dijkstra fungerar bara med **icke-negativa** kantvikter — en "väg" kan inte ha negativ längd. Behöver du hantera negativa vikter (ovanligt i praktiken, men förekommer i vissa finansiella grafmodeller) krävs en annan algoritm, t.ex. Bellman-Ford.

Snurrigt? Rita fem prickar på ett papper, sätt siffror på strecken och kör algoritmen för hand en gång. Då sitter det.

## TL;DR

Dijkstras algoritm hittar den kortaste vägen från en startpunkt till alla andra noder i en viktad graf, genom att girigt alltid utforska den för närvarande billigaste kända vägen först. `PriorityQueue` i Java gör implementationen rakt fram.
