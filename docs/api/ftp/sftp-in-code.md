---
title: SFTP-Filhantering i Java
description: "SFTP från Java: samma sak som FTP, fast krypterat."
grand_parent: APIer
author: Marcus Ackre Medina
parent: FTP
nav_order: 30
---
# SFTP-Filhantering i Java

Samma sak som FTP, fast nu låser vi dörren efter oss.

SFTP står för Secure File Transfer Protocol och är ett säkert sätt att överföra filer över ett nätverk. För att kunna arbeta med SFTP i Java kan vi använda biblioteket JSch. Lägg till det i ditt Maven-projekt genom att lägga till följande i `pom.xml`:

```xml
<dependencies>
    <!-- Lägg till JSch beroendet här -->
    <dependency>
        <groupId>com.jcraft</groupId>
        <artifactId>jsch</artifactId>
        <version>0.1.55</version>
    </dependency>
</dependencies>
```

## Anslut till servern

För att ansluta till en SFTP-server i Java använder du JSch-biblioteket. Skapa en ny session och ange serverns adress:

```java
JSch jsch = new JSch();
Session session = jsch.getSession("username", "sftp.example.com", 22);
session.setPassword("password");
session.connect();
ChannelSftp sftpChannel = (ChannelSftp) session.openChannel("sftp");
sftpChannel.connect();
```

## Lista filer

För att lista filer på servern:

```java
Vector<ChannelSftp.LsEntry> list = sftpChannel.ls(".");
for (ChannelSftp.LsEntry entry : list) {
    System.out.println(entry.getFilename());
}
```

## Skapa, läsa, radera och andra operationer

Med `ChannelSftp`, kan du utföra alla dina filoperationer, som att ladda upp, ladda ner, radera, och så vidare:

```java
// Skapa eller skriv till fil
sftpChannel.put(new FileInputStream("local_file.txt"), "remote_file.txt");

// Läsa en fil
sftpChannel.get("remote_file.txt", "local_file.txt");

// Radera en fil
sftpChannel.rm("remote_file.txt");

// Radera en katalog
sftpChannel.rmdir("remote_dir");

// Skapa en katalog
sftpChannel.mkdir("new_dir");

// Ändra katalog
sftpChannel.cd("new_dir");
```

## Stäng anslutningen

När du är klar med SFTP-anslutningen, stäng kanalen och sessionen:

```java
sftpChannel.disconnect();
session.disconnect();
```

## Slutsats

Inte så farligt, eller hur? Glöm inte att stänga både kanalen och sessionen. Mer om biblioteket finns på [JSch's officiella webbplats](http://www.jcraft.com/jsch/).

## Obligatorisk dad joke:

Varför var SFTP:n stolt? Eftersom det alltid höll saker låsta och säkra! 😄
