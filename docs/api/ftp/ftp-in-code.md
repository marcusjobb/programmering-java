---
title: FTP-Filhantering i Java
description: "Ladda upp och ladda ner filer via FTP från Java-kod."
grand_parent: APIer
author: Marcus Ackre Medina
parent: FTP
nav_order: 20
---
# FTP-Filhantering i Java

Har du någonsin dragit filer till en server för hand, om och om igen? Då låter vi Java göra det åt dig.

För att kunna arbeta med FTP behöver du lägga till ett externt bibliotek till ditt projekt. I det här exemplet använder vi Apache Commons Net, som är ett vanligt bibliotek för att arbeta med FTP i Java. Du kan lägga till biblioteket i Maven-projektet genom att lägga till följande i `pom.xml`:

```xml
    <dependencies>
        <!-- Lägg till Apache Commons Net beroendet här -->
        <dependency>
            <groupId>commons-net</groupId>
            <artifactId>commons-net</artifactId>
            <version>3.8.0</version>
        </dependency>
    </dependencies>
```

## Anslut till servern

För att ansluta till en FTP-server i Java använder du klassen `FTPClient` från paketet `org.apache.commons.net.ftp`. För att skapa en ny instans av klassen behöver du ange en `String` med serverns adress:

```java
FTPClient client = new FTPClient();
client.connect("ftp.example.com");
```

## Logga in

När du har anslutit till servern behöver du logga in med ett användarnamn och lösenord. Detta görs med metoden `login`:

```java
client.login("username", "password");
```

## Lista filer

För att lista filer på servern använder du metoden `listFiles`:

```java
FTPFile[] files = client.listFiles();
```

## Skapa en ny fil

För att skapa en ny fil på servern använder du metoden `storeFile`:

```java
client.storeFile("new_file.txt", new ByteArrayInputStream("".getBytes()));
```

## Läsa en fil

För att läsa en fil från servern använder du metoden `retrieveFile`:

```java
client.retrieveFile("file_to_read.txt", new FileOutputStream("local_file.txt"));
```

## Radera en fil

För att radera en fil på servern använder du metoden `deleteFile`:

```java
client.deleteFile("file_to_delete.txt");
```

## Kopiera från lokal dator till servern

För att kopiera en fil från din lokala dator till servern använder du metoden `storeFile`:

```java
client.storeFile("local_file.txt", new FileInputStream("local_file.txt"));
```

## Kopiera från servern till lokal dator

För att kopiera en fil från servern till din lokala dator använder du metoden `retrieveFile`:

```java
client.retrieveFile("server_file.txt", new FileOutputStream("server_file.txt"));
```

## Hantera multipla filer

För att hantera flera filer åt gången loopar du igenom filnamnen och laddar upp dem en i taget med `storeFile`:

```java
for (String filename : new String[] { "file1.txt", "file2.txt", "file3.txt" }) {
    client.storeFile(filename, new FileInputStream(filename));
}
```

## Stäng anslutningen

När du är klar med FTP-anslutningen behöver du stänga den med metoden `disconnect`:

```java
client.disconnect();
```

## Exempel

Här är ett komplett exempel på hur du kan använda FTP i Java för att lista filer på en server:

```java
import java.io.IOException;
import java.net.SocketException;
import java.util.Arrays;

import org.apache.commons.net.ftp.FTPClient;
import org.apache.commons.net.ftp.FTPFile;

public class Main {

    public static void main(String[] args) throws SocketException, IOException {
        FTPClient client = new FTPClient();
        client.connect("ftp.example.com");
        client.login("username", "password");
        FTPFile[] files = client.listFiles();
        Arrays.stream(files).forEach(file -> System.out.println(file.getName()));
        client.disconnect();
    }

}
```

## Slutsats

Vad har vi lärt oss? Anslut, logga in, gör jobbet och glöm inte att koppla ner efter dig. Mer om biblioteket finns på [Apache Commons Net](https://commons.apache.org/proper/commons-net/).

## Obligatorisk dad-joke

Varför gick FTP:n till doktorn? Den kände sig inte synkroniserad!
