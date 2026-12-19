---
title: "JDK och Maven"
description: "Installera JDK (Java Development Kit) och Maven, och kontrollera att allt fungerar."
parent: "Installation"
nav_order: 60
---

# JDK och Maven

Två saker behövs för att göra något alls med Java: en **JDK** som kompilerar och kör koden, och **Maven** som bygger projektet och hämtar bibliotek åt dig.

## JDK

JDK betyder *Java Development Kit*. Den innehåller:

- `javac`, kompilatorn som gör om `.java` till `.class`
- `java`, som kör programmet
- biblioteken du importerar (`java.util`, `java.nio.file` och så vidare)

Den som bara ska *köra* Java-program klarar sig med en JRE, men du ska skriva dem, så du vill ha hela JDK:n.

[Hämta Eclipse Temurin (Adoptium)](https://adoptium.net/)

Välj en LTS-version (*Long Term Support*). Boken använder **Java 21**. Följ installationsguiden för ditt operativsystem.

### Kontrollera installationen

Öppna en terminal (Git Bash på Windows) och kör:

```bash
java -version
javac -version
```

Här är utskriften från datorn där boken skrevs:

```
openjdk version "21.0.13.1" 2026-11-17 LTS
OpenJDK Runtime Environment Temurin-21.0.13.1+2 (build 21.0.13.1+2-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.13.1+2 (build 21.0.13.1+2-LTS, mixed mode, sharing)
javac 21.0.13.1
```

Din version kan skilja sig, men börja den med `21` (eller senare) är du i hamn.

### JAVA_HOME

Många verktyg letar efter miljövariabeln `JAVA_HOME`, som ska peka på mappen där JDK:n ligger (mappen ovanför `bin`). Installationsguiden kan sätta den åt dig. Annars:

```bash
# Linux och Mac, lägg i ~/.bashrc eller ~/.zshrc
export JAVA_HOME=/sökväg/till/jdk-21
export PATH=$JAVA_HOME/bin:$PATH
```

På Windows sätter du den under *Systemegenskaper → Miljövariabler*.

## Ditt första program utan IDE

Skapa en fil `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hej världen!");
    }
}
```

Kompilera och kör:

```bash
javac Hello.java
java Hello
```

Filen måste heta som klassen, och du kör `java Hello`, inte `java Hello.class`. Sedan Java 11 går det också att köra en enda fil direkt med `java Hello.java`.

## Maven

Maven är byggverktyget som de flesta Java-projekt använder. Det:

- kompilerar projektet
- kör testerna
- paketerar programmet till en `.jar`
- hämtar bibliotek du beskriver i filen `pom.xml`

[Hämta Apache Maven](https://maven.apache.org/download.cgi)

Packa upp zip-filen någonstans fast, och lägg mappen `bin` i din `PATH`. IntelliJ har en egen Maven inbyggd, så i editorn behöver du inget extra, men i terminalen och på byggservern gör du det.

```bash
mvn -v
```

```
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /home/nionit/.jdk/apache-maven-3.9.9
Java version: 21.0.13.1, vendor: Eclipse Adoptium, runtime: /home/nionit/.jdk/jdk-21.0.13.1+2
```

(De första tre raderna av utskriften. Sökvägarna blir andra hos dig.)

### Ett minimalt Maven-projekt

Mappstrukturen är en konvention som Maven förväntar sig:

```
hello/
├── pom.xml
└── src/
    ├── main/java/se/nion/Hello.java
    └── test/java/se/nion/HelloTest.java
```

`pom.xml` (*Project Object Model*) beskriver projektet:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>se.nion</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>
        </plugins>
    </build>
</project>
```

Klassen `Hello.java`:

```java
package se.nion;

public class Hello {
    public static String greet(String name) {
        return "Hej " + name + "!";
    }

    public static void main(String[] args) {
        System.out.println(greet("världen"));
    }
}
```

Och ett test, `HelloTest.java`:

```java
package se.nion;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class HelloTest {
    @Test
    void greetsByName() {
        assertEquals("Hej Anna!", Hello.greet("Anna"));
    }
}
```

### Maven-kommandon du använder varje dag

```bash
mvn compile    # kompilera
mvn test       # kompilera och kör testerna
mvn package    # bygg en jar i target/
mvn clean      # radera target/
```

Kör man `mvn test` i projektet ovan slutar det så här:

```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s -- in se.nion.HelloTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Första gången hämtar Maven allt det behöver från internet och sparar det i `~/.m2`. Det tar en stund, nästa gång går det snabbt.

Allt Maven genererar hamnar i `target/`. Den mappen ska aldrig in i Git, se [Git-boken](https://marcusjobb.github.io/git-bok/grunder/gitignore/).

## TL;DR

- JDK = kompilator + körmiljö. Kontrollera med `java -version` och `javac -version`.
- Maven = byggverktyg. Allt beskrivs i `pom.xml`.
- `mvn test` kompilerar och kör testerna.
