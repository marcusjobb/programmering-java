---
title: "MySQL med Docker"
description: "Installera MySQL med Docker och docker-compose, starta phpMyAdmin, anslut från Java med JDBC."
parent: "SQL"
nav_order: 230
---

# MySQL med Docker

MySQL är en **serverdatabas** — till skillnad från SQLite finns det en process som körs och lyssnar på nätverksanrop. Docker gör installationen enkel: inga manuella installatörer, inga systemförändringar, och du kan ta bort allt utan spår.

---

## Fördelar och nackdelar

✅ Hanterar många samtidiga användare  
✅ Kraftfull och skalbar  
✅ Open source  
✅ Fungerar bra med PHP (LAMP-stack)

❌ Kräver server (lokal eller fjärr)  
❌ Mer komplex setup än SQLite  

---

## 1. Installera Docker Desktop

1. Ladda ner Docker Desktop från [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Installera med standardinställningar
3. Starta Docker Desktop
4. Verifiera: öppna terminal och kör `docker --version`

---

## 2. Starta MySQL + phpMyAdmin

Skapa filen `docker-compose.yml`:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql_dev
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_dev
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8080:80"
    depends_on:
      - mysql

volumes:
  mysql_data:
```

Starta:

```bash
docker-compose up -d
```

- MySQL körs på port `3306`
- phpMyAdmin på [http://localhost:8080](http://localhost:8080)
- `mysql_data` är en volym — data överlever omstart

---

## 3. Logga in i phpMyAdmin

1. Öppna [http://localhost:8080](http://localhost:8080)
2. Logga in med `appuser` / `apppassword`
3. Du ser databasen `myapp` i vänstermenyn

---

## 4. Ansluta från Java

### Lägg till beroende

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>26.10.0</version>
</dependency>
```

### JDBC

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

// Kompileras men körs bara mot en MySQL-container (se sidan MySQL med Docker)
public class MySqlDemo {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:mysql://localhost:3306/myapp";

        try (Connection connection = DriverManager.getConnection(url, "appuser", "apppassword");
             Statement statement = connection.createStatement();
             ResultSet rs = statement.executeQuery("SELECT * FROM Customers")) {
            while (rs.next()) {
                System.out.println(rs.getInt("CustomerId") + ": " + rs.getString("Name"));
            }
        }

        String sql = "INSERT INTO Customers (Name, Email) VALUES (?, ?)";
        try (Connection connection = DriverManager.getConnection(url, "appuser", "apppassword");
             PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, "Erik Svensson");
            ps.setString(2, "erik@example.com");
            ps.executeUpdate();
        }
    }
}
```

Första delen läser tabellen. Andra delen skickar värden som parametrar (`?`) i stället för att klistra in dem i SQL-strängen, se [SQL injection](sql-injection.md).

> ⚠️ Koden kompilerar, men är **inte körd** mot en MySQL-container i den här boken. Kör du den, kontrollera att tabellen `Customers` finns i databasen `myapp`.

---

## 5. ORM

Vill du ha objekt i stället för `ResultSet` används en ORM som Hibernate/JPA. Den hör till ORM-kapitlet och ingår inte här. Drivrutinen ovan behövs även då.

---

## 6. Backup och restore

```bash
# Backup
docker exec mysql_dev mysqldump -u appuser -p myapp > backup.sql

# Restore
docker exec -i mysql_dev mysql -u appuser -papppassword myapp < backup.sql
```

Eller via phpMyAdmin: fliken **Export** / **Import**.

---

## Vanliga fel

| Fel | Lösning |
|-----|---------|
| Unable to connect to any of the specified MySQL hosts | Kör `docker-compose up -d` och vänta 10 sekunder |
| Access denied for user | Kontrollera lösenord i connection string och docker-compose.yml |
| Port 3306 already used | Ändra till `"3307:3306"` i docker-compose.yml, uppdatera `Port=3307` i connection string |
