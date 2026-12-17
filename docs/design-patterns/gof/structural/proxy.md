---
title: Proxy
description: "Du vill lägga till kontroll innan ett objekt faktiskt nås, till exempel skjuta upp en dyr initiering tills den behövs eller kontrollera behörighet."
parent: "Strukturmönster (Structural)"
nav_order: 70
---

# Proxy

## Problemet

Du vill lägga till kontroll innan ett objekt faktiskt nås, till exempel skjuta upp en dyr initiering tills den verkligen behövs (lazy loading), eller kontrollera behörighet innan åtkomst tillåts.

## Lösningen

```java
interface Image {
    void display();
}

// Det riktiga, dyra objektet
class RealImage implements Image {
    private final String filename;

    RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();   // Dyr operation: vill undvikas tills den faktiskt behövs
    }

    private void loadFromDisk() {
        System.out.println("Laddar " + filename + " från disk...");
    }

    @Override
    public void display() {
        System.out.println("Visar " + filename);
    }
}

// Proxyn: samma interface, men skjuter upp den dyra delen
class ImageProxy implements Image {
    private final String filename;
    private RealImage realImage;   // Skapas inte förrän den behövs

    ImageProxy(String filename) {
        this.filename = filename;
    }

    @Override
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(filename);   // Lazy loading: laddas första gången display() anropas
        }
        realImage.display();
    }
}
```

```java
Image image = new ImageProxy("stor_bild.jpg");
System.out.println("Proxyn skapad, inget laddat än");

image.display();   // Först HÄR laddas filen faktiskt
```

Anroparen ser bara `Image`. Den vet aldrig om den pratar med den riktiga bilden eller en proxy som skjuter upp arbetet.

## Dynamisk proxy

Skriver du en proxy för hand måste du implementera varje metod i interfacet. Java kan bygga proxyn åt dig vid körning med `java.lang.reflect.Proxy`, och då räcker det med en enda metod som får alla anrop. Här loggar vi före och efter:

```java
var real = new RealImage("liten_bild.png");
InvocationHandler logging = (proxy, method, methodArgs) -> {
    System.out.println("Före " + method.getName());
    var result = method.invoke(real, methodArgs);
    System.out.println("Efter " + method.getName());
    return result;
};
Image logged = (Image) Proxy.newProxyInstance(
        Image.class.getClassLoader(), new Class<?>[] { Image.class }, logging);
logged.display();
// Laddar liten_bild.png från disk...
// Före display
// Visar liten_bild.png
// Efter display
```

Det fungerar bara för interface, inte för klasser. Samma teknik ligger bakom mycket "magi" i ramverk, men hur ett visst ramverk använder den har jag inte kontrollerat här.

## Liknelsen — en webbproxy

En vanlig webbproxy gör samma sak för nätverkstrafik: agerar mellanhand mellan dig och servern, och kan lägga till cache, loggning eller säkerhetskontroller utan att varken klienten eller servern märker det.

## TL;DR

Proxy har samma gränssnitt som det riktiga objektet men lägger till kontroll (lazy loading, behörighetskontroll, loggning) innan, eller i stället för, att faktiskt nå det. Anroparen märker aldrig skillnaden.
