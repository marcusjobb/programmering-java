---
title: "application.properties och connection strings"
description: "Hur du strukturerar connection strings för SQLite, MySQL, PostgreSQL, SQL Server och MongoDB i en properties-fil och läser dem i Java."
parent: "SQL"
nav_order: 210
---

# application.properties och connection strings

Istället för att hårdkoda connection strings i koden lägger du dem i en konfigurationsfil. I Java är det vanligast med en `.properties`-fil i `src/main/resources/`.

---

## Struktur för alla databaser

`src/main/resources/application.properties`:

```properties
db.sqlite.url=jdbc:sqlite:app.db

db.mysql.url=jdbc:mysql://localhost:3306/myapp
db.mysql.user=appuser
db.mysql.password=apppassword

db.postgres.url=jdbc:postgresql://localhost:5432/myapp

db.sqlserver.url=jdbc:sqlserver://localhost:1433;databaseName=MyApp;encrypt=true;trustServerCertificate=true

db.mongodb.url=mongodb://admin:adminpassword@localhost:27017
```

---

## Läsa i Java

Klassen `java.util.Properties` ingår i JDK:n. Filen i `resources/` hamnar på *classpath*, och du läser den med `getResourceAsStream`:

```java
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;

public class Config {
    public static void main(String[] args) throws IOException {
        Properties props = new Properties();
        try (InputStream in = Config.class.getResourceAsStream("/application.properties")) {
            props.load(in);
        }
        String url = props.getProperty("db.sqlite.url");
        System.out.println(url);
        // Miljövariabel går före filen, så att lösenord inte behöver ligga i git
        String password = System.getenv().getOrDefault("DB_PASSWORD", props.getProperty("db.mysql.password"));
        System.out.println("Lösenord hämtat: " + (password != null));
    }
}
```

Utskrift:

```
jdbc:sqlite:app.db
Lösenord hämtat: true
```

Lägg märke till raden med `System.getenv`. **Lösenord ska inte ligga i en fil som hamnar i git.** Ha en miljövariabel som går före filen, eller lägg riktiga lösenord i en fil som står i `.gitignore`.

---

## Med ett ramverk

I ett Spring Boot-projekt läses `application.properties` automatiskt och värdena kan skickas in där de behövs, så du skriver inte `getResourceAsStream` själv. Spring ligger utanför den här sidan (se kapitlet om webb), men filformatet är detsamma som ovan.
