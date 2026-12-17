---
title: Sökalgoritmer
description: "Hur hittar du ett värde i en samling utan att kontrollera varje element i onödan? Det är frågan sökalgoritmer svarar på."
parent: Algoritmer
nav_order: 20
---

# Sökalgoritmer

Hur hittar du ett värde i en samling utan att kontrollera varje element i onödan? Det är frågan sökalgoritmer svarar på.

## TL;DR

- Linjär sökning: gå ett steg i taget — `O(n)`. Enkel, inget krav på ordning.
- Binär sökning: halvera möjlighetsrymden varje steg — `O(log n)`. Kräver sorterad lista.
- Välj strategi utifrån hur ofta du söker och om listan är sorterad.

---

## Linjär sökning

Gå igenom varje element tills du hittar rätt.

```java
public static <T> int linearSearch(Iterable<T> source, T goal) {
    int index = 0;
    for (T item : source) {
        if (item.equals(goal)) return index;
        index++;
    }
    return -1;
}
```

**Komplexitet:** `O(n)` — varje element besöks som mest en gång.

Välj linjär sökning när:
- Listan är kort (under ~50 element).
- Du söker i en ström du inte kan hoppa i (fil rad för rad, nätverkspaket).
- Listan är osorterad och du inte vill sortera.

---

## Binär sökning

Avfärda halva listan i varje steg. Fungerar bara på sorterade listor.

```java
public static <T extends Comparable<T>> int binarySearch(List<T> source, T goal) {
    int left = 0;
    int right = source.size() - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2; // undviker overflow
        int comparison = source.get(mid).compareTo(goal);

        if (comparison == 0) return mid;
        if (comparison < 0) left = mid + 1;
        else right = mid - 1;
    }

    return -1;
}
```

**Komplexitet:** `O(log n)` — 1 miljon element kräver max 20 jämförelser.

Välj binär sökning när:
- Listan är sorterad och förändras sällan.
- Du söker upprepade gånger i samma data.
- Svaret måste komma snabbt.

Prova båda på en sorterad lista:

```java
List<String> names = List.of("Anna", "Kalle", "Pelle", "Sara");

System.out.println(linearSearch(names, "Pelle"));   // 2
System.out.println(binarySearch(names, "Kalle"));   // 1
System.out.println(binarySearch(names, "Zorro"));   // -1
```

---

## Gissa talet — binär sökning i praktiken

Du har säkert spelat "jag tänker på ett tal mellan 1 och 100, gissa vilket" — antingen som spelare eller som
programmerare som byggt spelet. Om du gissade slumpmässigt gjorde du en linjär sökning. Men gissade du på
*mitten* av det som var kvar varje gång ("50... för högt... 25... för lågt... 37...") körde du binär sökning
för hand, utan att veta om det.

Vänder vi på spelet — datorn ska gissa **ditt** tal så snabbt som möjligt — blir det uppenbart att det är
exakt samma algoritm som `binarySearch` ovan:

```java
import java.util.Scanner;

public class GuessTheNumber {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int min = 1;
        int max = 100;
        int attempts = 0;

        while (min <= max) {
            attempts++;
            int guess = min + (max - min) / 2; // samma halvering som mid i binarySearch

            System.out.print("Försök " + attempts + ": Är talet " + guess + "? (h=högre, l=lägre, r=rätt) ");
            String answer = scanner.nextLine();

            if (answer.equals("r")) {
                System.out.println("Hittade det på " + attempts + " försök.");
                break;
            } else if (answer.equals("h")) {
                min = guess + 1;
            } else {
                max = guess - 1;
            }
        }
    }
}
```

Med tal mellan 1 och 100 behöver datorn **aldrig** fler än 7 försök (2⁷ = 128 ≥ 100), oavsett vilket tal du
väljer — samma `O(log n)` som i teorin ovan, fast som ett samtal i stället för en sökning i en array. Vi lät
en testkörning gissa varje tal från 1 till 100: värsta fallet blev 7 försök. Jämför
med en spelare som gissar slumpmässigt: den kan i värsta fall behöva 100 försök.

---

## Snabbguide

| Situation                            | Algoritm         | Kommentar                                        |
|--------------------------------------|------------------|--------------------------------------------------|
| Lista med < 50 element               | Linjär           | Inte värt att sortera för en sökning              |
| Stort sorterat register              | Binär            | Logaritmisk tid, bäst vid återkommande sökningar |
| Data uppdateras ofta                 | Linjär / HashSet | Binär kräver omsortering vid varje ändring        |
| Söker i ström (fil, nätverk)         | Linjär           | Kan inte hoppa i ett flöde                        |
| Behöver alla träffar, inte bara en   | Linjär           | Binär hittar bara en matchning                    |

---

## Använd standardbiblioteket

Du behöver sällan rulla eget:

```java
List<String> nameList = new ArrayList<>(List.of("Sara", "Anna", "Pelle", "Kalle"));
Collections.sort(nameList); // Sortera först!

int index = Collections.binarySearch(nameList, "Kalle");
System.out.println(index);   // 1

// Hittas inte värdet får du -(insättningspunkt) - 1
int missing = Collections.binarySearch(nameList, "Lisa");
System.out.println(missing);   // -3, alltså insättningspunkt 2

// Samma sak för arrayer
int[] numbers = {1, 3, 5, 7, 9};
System.out.println(Arrays.binarySearch(numbers, 7));   // 3

// För existenskontroll: byt List mot HashSet
Set<String> names = new HashSet<>(nameList);
boolean exists = names.contains("Kalle"); // O(1)
```

---

Har du slagit upp ett ord i en pappersordbok? Du öppnade mitt i och bläddrade åt rätt håll. Binär sökning, utan att du visste om det.

## Vanliga misstag

- **Glömmer att sortera** innan binär sökning — resultatet är odefinierat.
- **Halverar fel**: `(left + right) / 2` kan overflowa för stora int-värden. Använd `left + (right - left) / 2`.
- **Upprepar linjär sökning** på stora listor — varje anrop kostar `O(n)`. Sortera en gång och sök binärt, eller använd `HashMap`/`HashSet`.
- **Rätt jämförelselogik**: typen måste implementera `Comparable<T>`, eller skicka in en `Comparator<T>` (`Collections.binarySearch(lista, nyckel, comparator)`).

---

## Vidare

- Stream-metoderna `findFirst`, `anyMatch` och `filter` använder linjär logik under huven.
- B-träd och tries är datastrukturer som har sökning inbyggt i sin uppbyggnad — relevanta när samlingar växer till miljoner element.

---

## Övningar

1. Implementera linjär sökning som returnerar **alla** index där ett värde förekommer (inte bara det första).
2. Skriv en binär sökning som tar en `Comparator<T>` som parameter, så att du kan söka i både stigande och fallande listor.
3. Bygg en hjälpklass som automatiskt väljer sökstrategi baserat på listans storlek och om den är sorterad.
