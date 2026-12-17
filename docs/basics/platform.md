---
title: Hur plattformen är uppbyggd
author: Marcus Ackre Medina
description: "Innan du skriver din första rad Java är det värt att förstå vad som händer när koden körs: JDK, JRE, JVM och bytekod."
parent: Grunder
nav_order: 10
---
# Hur plattformen är uppbyggd

Innan du skriver din första rad kod är det värt att förstå vad som faktiskt händer när koden körs. Det gör flera senare begrepp mycket lättare: varför Java kallas plattformsoberoende, varför `javac` och `java` är två olika program och varför Kotlin och Scala kan köra i samma värld som Java.

## När du läst detta ska du kunna

- Förklara skillnaden mellan JDK, JRE och JVM
- Beskriva kedjan från `.java`-fil till körande program
- Förklara vad bytekod är och varför den finns
- Titta på bytekod med `javap`

## Kedjan från kod till körning

```text
Hello.java  (din källkod)
    ↓  kompileras av javac
Hello.class  (bytekod)
    ↓  läses in av JVM
tolkning + JIT-kompilering
    ↓
Maskinkod
    ↓
Operativsystemet
```

| Steg | Namn | Vad det gör |
|------|------|-------------|
| 1 | **javac** (Java-kompilatorn) | Översätter `.java` till bytekod. Inte maskinkod. |
| 2 | **Bytekod** (`.class`) | Ett mellanspråk som är lika på Windows, Linux och macOS |
| 3 | **JVM** (Java Virtual Machine) | Läser in klassfilerna, kontrollerar dem, hanterar minnet (garbage collection) |
| 4 | **JIT** (Just-In-Time) | JVM:en översätter de delar som körs ofta till riktig maskinkod medan programmet går |
| 5 | **Maskinkod** | Det processorn faktiskt kör |

## JDK, JRE och JVM

Tre förkortningar som alla blandar ihop första veckan. De sitter i varandra som ryska dockor:

| Förkortning | Står för | Innehåller | Vem behöver den? |
|-------------|----------|------------|------------------|
| **JVM** | Java Virtual Machine | Motorn som kör bytekod | Alla som kör Java |
| **JRE** | Java Runtime Environment | JVM + standardbiblioteket (`java.lang`, `java.util`, ...) | Den som bara ska *köra* program |
| **JDK** | Java Development Kit | JRE + `javac`, `javap`, `jar`, `jshell` och andra verktyg | Du, som ska *skriva* program |

Du installerar alltså ett **JDK**. Sedan Java 11 levereras Java inte längre som ett separat JRE-paket från Oracle, så i praktiken är det JDK du hämtar oavsett om du ska utveckla eller bara köra.

## Se det själv

Ett litet program:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hej, JVM!");
    }
}
```

Kompilera och kör:

```text
javac Hello.java
java Hello
```

```text
Hej, JVM!
```

Efter `javac` ligger det en `Hello.class` bredvid källkoden. Den går att läsa med `javap`, som skriver ut bytekoden i läsbar form:

```text
javap -c Hello
```

```text
Compiled from "Hello.java"
public class Hello {
  public Hello();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: getstatic     #7                  // Field java/lang/System.out:Ljava/io/PrintStream;
       3: ldc           #13                 // String Hej, JVM!
       5: invokevirtual #15                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
       8: return
}
```

Lägg märke till konstruktorn `Hello()` som du aldrig skrev. Kompilatorn la till den åt dig. Och `ldc ... String Hej, JVM!` är just din textsträng, inlagd i klassfilen.

Öppnar du `Hello.class` i en hex-editor börjar den alltid med bytena `CA FE BA BE`. Det är Javas magiska tal, och ja, det är avsiktligt skämtsamt.

## Varför ett mellansteg?

Varför inte kompilera direkt till maskinkod, som C gör?

**Plattformsoberoende.** Samma `.class`-filer kan köras på alla system som har en JVM. Det är JVM:en, inte din kod, som är byggd för just det operativsystemet. "Write once, run anywhere" är Javas gamla slagord.

**Språkoberoende.** Kotlin, Scala och Groovy kompilerar också till bytekod. Ett Kotlin-bibliotek kan användas från Java utan omvägar, för JVM:en bryr sig inte om vilket språk bytekoden kom från.

## Kompilera och köra i ett steg

Sedan Java 11 kan du köra en enda källfil direkt. Då kompilerar `java` i minnet och startar programmet, utan någon `.class`-fil på disk:

```text
java Hello.java
```

Bra för små experiment. För riktiga projekt använder du Maven eller Gradle, som sköter `javac` åt dig.

Verkar det mycket innan du ens skrivit en rad? Ingen fara. Du trycker på play, resten sker automagiskt.

## TL;DR

Din Java-kod blir aldrig maskinkod direkt. `javac` gör bytekod, och JVM:en kör den och JIT-kompilerar det som används ofta. JDK är verktygslådan du installerar, JRE är det som krävs för att köra, JVM är motorn.
