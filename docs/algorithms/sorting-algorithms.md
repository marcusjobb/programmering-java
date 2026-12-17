---
title: Sorteringsalgoritmer
description: "Du har redan använt Arrays.sort() och sorted() utan att tänka på vad som faktiskt händer under huven. Den här sidan öppnar upp den svarta lådan."
parent: Algoritmer
nav_order: 10
---

# Sorteringsalgoritmer

Ge någon en blandad kortlek och säg "sortera". Hur skulle du göra? Grattis, du har just börjat designa en algoritm.

Du har redan använt `Arrays.sort()` och `sorted()` (se [Streams](../data-structures/linq-streams.md)) utan att tänka på vad som faktiskt händer under huven. Den här sidan öppnar upp den svarta lådan.

> **Se dem i rörelse:** [Sorteringsalgoritmer som folkdans — spellista](https://www.youtube.com/playlist?list=PLKz9ISqcKAGDRVYAlEpWwbOwQTvLLPDq1). Varje algoritm visualiserad som en dans — det låter absurt, men att *se* jämförelserna och bytena ske i rörelse gör komplexiteten mycket mer konkret än att bara läsa kod.

## TL;DR

- **Bubble Sort** och **Selection Sort** — enkla att förstå, `O(n²)`, bra för undervisning, dåliga för stora listor.
- **Insertion Sort** — `O(n²)` värsta fall, men riktigt snabb på nästan sorterad data.
- **Merge Sort** — `O(n log n)` garanterat, stabil, men använder extra minne.
- **Quick Sort** — `O(n log n)` i snitt, snabbast i praktiken, men `O(n²)` i värsta fall.
- I Java behöver du sällan skriva någon av dem för hand — `Arrays.sort()`, `List.sort()` och `sorted()` räcker. Förstå dem ändå — det är grunden för att veta *varför* vissa operationer är långsamma.

## Bubble Sort — den enklaste att förstå

Jämför grannar, byt om de står fel, upprepa tills inget byts längre. Namnet kommer av att stora värden "bubblar upp" mot slutet, ett steg i taget.

```java
public static void bubbleSort(int[] data) {
    for (int i = 0; i < data.length - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < data.length - i - 1; j++) {
            if (data[j] > data[j + 1]) {
                int temp = data[j];
                data[j] = data[j + 1];
                data[j + 1] = temp;
                swapped = true;
            }
        }
        if (!swapped) return; // inget byttes: redan sorterat
    }
}
```

Java har ingen tuple-swap som `(a, b) = (b, a)`, så vi byter plats med en tillfällig variabel, `temp`. Det är hela tricket.

**Komplexitet:** `O(n²)` — för varje element, gå igenom nästan hela resten av listan igen. Tack vare `swapped` kan metoden avsluta direkt på en redan sorterad lista, då blir bästa fallet `O(n)`.

## Selection Sort — hitta minsta, byt in

Gå igenom listan, hitta det minsta elementet, byt plats med det första osorterade elementet. Upprepa för nästa position.

```java
public static void selectionSort(int[] data) {
    for (int i = 0; i < data.length - 1; i++) {
        int minIndex = i;
        for (int j = i + 1; j < data.length; j++) {
            if (data[j] < data[minIndex]) {
                minIndex = j;
            }
        }
        int temp = data[i];
        data[i] = data[minIndex];
        data[minIndex] = temp;
    }
}
```

**Komplexitet:** `O(n²)` — men gör alltid exakt lika många jämförelser oavsett indata, till skillnad från Bubble Sort som kan avsluta tidigt på nästan sorterad data.

## Insertion Sort — som att sortera spelkort i handen

Bygg upp en sorterad del av listan i taget, genom att sätta in nästa element på rätt plats — precis som när du sorterar kort i handen medan du delas dem.

```java
public static void insertionSort(int[] data) {
    for (int i = 1; i < data.length; i++) {
        int current = data[i];
        int j = i - 1;

        while (j >= 0 && data[j] > current) {
            data[j + 1] = data[j];
            j--;
        }
        data[j + 1] = current;
    }
}
```

**Komplexitet:** `O(n²)` värsta fall, men `O(n)` om listan redan nästan är sorterad — betydligt snabbare i praktiken för sådan data än Bubble och Selection Sort.

## Merge Sort — dela, sortera, slå ihop

Dela listan i halvor rekursivt tills varje del bara har ett element (redan "sorterat" per definition), slå sedan ihop halvorna i sorterad ordning.

```java
public static int[] mergeSort(int[] data) {
    if (data.length <= 1) return data;

    int mid = data.length / 2;
    int[] left = mergeSort(Arrays.copyOfRange(data, 0, mid));
    int[] right = mergeSort(Arrays.copyOfRange(data, mid, data.length));

    return merge(left, right);
}

private static int[] merge(int[] left, int[] right) {
    int[] result = new int[left.length + right.length];
    int i = 0, j = 0, k = 0;

    while (i < left.length && j < right.length) {
        result[k++] = left[i] <= right[j] ? left[i++] : right[j++];
    }
    while (i < left.length) result[k++] = left[i++];
    while (j < right.length) result[k++] = right[j++];

    return result;
}
```

`Arrays.copyOfRange(data, från, till)` ger en ny array med elementen från och med `från` till men inte med `till`.

**Komplexitet:** `O(n log n)` garanterat — alltid, oavsett indata. Priset: den allokerar nya arrayer under vägen, till skillnad från de tidigare algoritmerna som sorterar på plats.

## Quick Sort — snabbast i praktiken

Välj ett "pivot"-element, partitionera listan så att allt mindre hamnar till vänster och allt större till höger, sortera sedan varje sida rekursivt.

```java
public static void quickSort(int[] data, int low, int high) {
    if (low >= high) return;

    int pivot = data[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (data[j] < pivot) {
            i++;
            int temp = data[i];
            data[i] = data[j];
            data[j] = temp;
        }
    }
    int temp = data[i + 1];
    data[i + 1] = data[high];
    data[high] = temp;

    int pivotIndex = i + 1;
    quickSort(data, low, pivotIndex - 1);
    quickSort(data, pivotIndex + 1, high);
}
```

**Komplexitet:** `O(n log n)` i genomsnitt — och i praktiken ofta snabbast av alla här, tack vare bra cache-lokalitet. Värsta fall är `O(n²)` (redan sorterad data med ett dåligt pivot-val), men moderna implementationer väljer pivot smart för att nästan alltid undvika det.

## Prova dem

```java
int[] start = {5, 2, 8, 1, 9, 3};

int[] a = start.clone();
bubbleSort(a);
System.out.println("Bubble:    " + Arrays.toString(a));
```

Alla fem algoritmerna ger samma svar på `{5, 2, 8, 1, 9, 3}`:

```text
Bubble:    [1, 2, 3, 5, 8, 9]
Selection: [1, 2, 3, 5, 8, 9]
Insertion: [1, 2, 3, 5, 8, 9]
Merge:     [1, 2, 3, 5, 8, 9]
Quick:     [1, 2, 3, 5, 8, 9]
```

Vi körde dessutom alla fem mot `Arrays.sort()` på tusen slumpade arrayer, och de stämde varje gång. Ett kort test slår "det borde fungera".

## Jämförelse

| Algoritm | Bäst | Värsta | Extra minne | Stabil |
|---|---|---|---|---|
| Bubble Sort | `O(n)` | `O(n²)` | Nej | Ja |
| Selection Sort | `O(n²)` | `O(n²)` | Nej | Nej |
| Insertion Sort | `O(n)` | `O(n²)` | Nej | Ja |
| Merge Sort | `O(n log n)` | `O(n log n)` | Ja | Ja |
| Quick Sort | `O(n log n)` | `O(n²)` | Nej (in-place) | Nej |

"Stabil" betyder att element med lika värde behåller sin inbördes ordning efter sortering — relevant t.ex. om du sorterar en redan namnsorterad lista på ålder, och vill att personer med samma ålder fortfarande står i bokstavsordning.

## Använd standardbiblioteket i praktiken

```java
int[] tal = {5, 2, 8, 1};
Arrays.sort(tal);   // [1, 2, 5, 8]

List<String> namn = new ArrayList<>(List.of("Björn", "Anna", "Cesar"));
Collections.sort(namn);   // [Anna, Björn, Cesar]

List<String> omvänd = namn.stream()
    .sorted(Comparator.reverseOrder())
    .toList();   // [Cesar, Björn, Anna] — en ny lista
```

Sortera objekt med en `Comparator`. Här sorterar vi på ålder, och eftersom `List.sort()` är stabil står Anna kvar före Cesar (båda är 30):

```java
record Person(String name, int age) {}

List<Person> folk = new ArrayList<>(List.of(
    new Person("Anna", 30), new Person("Björn", 25),
    new Person("Cesar", 30), new Person("Doris", 25)));

folk.sort(Comparator.comparingInt(Person::age));
```

```text
[Person[name=Björn, age=25], Person[name=Doris, age=25], Person[name=Anna, age=30], Person[name=Cesar, age=30]]
```

Vilken algoritm som körs bestämmer Java åt dig. `Arrays.sort()` på primitiva typer som `int[]` använder en variant av Quick Sort (dual-pivot), medan sortering av objekt (`List.sort()`, `Arrays.sort(T[])`) använder TimSort, en stabil hybrid av Merge Sort och Insertion Sort. Därför är sortering av objekt stabil och sortering av `int[]` inte behöver vara det (för primitiva värden syns det ändå inte). Du behöver aldrig implementera Quick Sort för hand i produktionskod. Förståelsen ovan är till för att veta *varför* den är snabb, och för att kunna resonera om komplexitet när du väljer datastruktur.

## TL;DR

Fem klassiska sorteringsalgoritmer, alla med samma mål men olika avvägningar mellan enkelhet, minnesanvändning och värsta-falls-prestanda. I Java räcker `Arrays.sort()`, `List.sort()` och `sorted()` nästan alltid — men att förstå vad de gör under huven gör dig bättre på att avgöra *varför* en operation är långsam.
