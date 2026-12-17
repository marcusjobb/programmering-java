---
title: Package-private
description: "Package-private är Javas standardåtkomst: ingen modifierare alls. Klassen, metoden eller fältet är tillgängligt för alla klasser i samma paket."
author: Marcus Ackre Medina
grand_parent: Objektorienterad programmering (OOP)
parent: Åtkomstmoderator
nav_order: 10
---
# Package-private

Package-private är Javas standardåtkomst: ingen modifierare alls. Klassen, metoden eller fältet är tillgängligt för alla klasser i samma paket.

## Beskrivning

Skriver du varken `public`, `protected` eller `private` får medlemmen **package-private** åtkomst. Det finns inget nyckelord för den (det är det som skiljer Java från C#:s `internal`). Är det en klass som saknar modifierare syns den bara i sitt eget paket. Det är bra när du vill dela kod mellan klasser i samma paket men inte med resten av programmet.

Ett paket är i praktiken en mapp: `pkg.a` ligger i `pkg/a/`.

## Exempel

Klassen `Secret` är package-private, och så är dess fält och metod:

```java
package pkg.a;

// Ingen modifierare = package-private: syns bara i paketet pkg.a
class Secret {
    String code = "1234";            // package-private fält
    void reveal() { System.out.println("Koden är " + code); }
}
```

`Vault` ligger i samma paket och kan använda `Secret` fritt. Själv är `Vault` `public`, så den syns överallt:

```java
package pkg.a;

public class Vault {
    public void open() {
        Secret s = new Secret();   // samma paket: går bra
        s.reveal();
    }
}
```

En klass i ett annat paket kan anropa `Vault`, men inte röra `Secret`:

```java
package pkg.b;

import pkg.a.Vault;

public class Thief {
    public static void main(String[] args) {
        new Vault().open();          // OK: Vault är public
        // pkg.a.Secret s = null;    // kompileringsfel
    }
}
```

Kör vi `Thief` får vi `Koden är 1234`. Tar vi bort kommentaren på raden med `Secret` säger kompilatorn:

```
error: Secret is not public in pkg.a; cannot be accessed from outside package
```

Så `Vault` ger andra en kontrollerad väg in (`open()`), medan detaljerna förblir dolda. Package-private är "publik" enbart för klasser i samma paket.

Observera att subklasser i andra paket inte heller ser package-private medlemmar. Det är en skillnad mot [Protected](protected.md), som släpper in dem.
