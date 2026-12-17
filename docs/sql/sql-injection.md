---
title: SQL injection
description: "SQL injection är en av de äldsta och farligaste säkerhetsbristerna inom webbutveckling — och en av de enklaste att undvika, om man vet vad man ska se upp…"
parent: SQL
nav_order: 140
---
# SQL injection

SQL injection är en av de äldsta och farligaste säkerhetsbristerna inom webbutveckling — och en av de enklaste att undvika, om man vet vad man ska se upp med. Den uppstår när användarens input klistras rakt in i en SQL-fråga istället för att skickas som ett separat, ofarligt värde.

## När du läst detta ska du kunna

- Förklara vad SQL injection är och varför det uppstår
- Känna igen sårbar kod som bygger SQL-frågor genom strängkonkatenering
- Skydda dig med parametriserade frågor

## Problemet — att bygga en fråga med strängar

Tänk dig en inloggningsruta som letar upp en användare baserat på det angivna användarnamnet:

```java
String username = scanner.nextLine();
String sql = "SELECT * FROM Users WHERE Username = '" + username + "'";
```

Så länge `username` är ett vanligt namn fungerar det här utmärkt. Problemet är att `username` kommer direkt från användaren — och SQL-motorn kan inte skilja på "data" och "kod" i den hopklistrade strängen. Om någon skriver in `' OR '1'='1` som användarnamn blir frågan:

```sql
SELECT * FROM Users WHERE Username = '' OR '1'='1'
```

`'1'='1'` är alltid sant, så villkoret matchar **alla** rader i tabellen — inloggningen returnerar plötsligt hela användarlistan istället för noll träffar. Med lite mer avancerad input kan en angripare på samma sätt läsa ut data de inte ska se, ändra data, eller i värsta fall radera hela tabeller:

```sql
SELECT * FROM Users WHERE Username = ''; DROP TABLE Users; --'
```

Det som gör SQL injection farligt är just det här: koden ser oskyldig ut, kompilerar utan varning, och fungerar felfritt i alla vanliga tester — sårbarheten syns först när någon aktivt utnyttjar den.

> Om du undrar varifrån skämtet "Bobby Tables" kommer: [xkcd #327 — Exploits of a Mom](https://xkcd.com/327/) är den klassiska förklaringen av SQL injection, med en son som döpts till `Robert'); DROP TABLE Students;--`. Skolans elevregister raderas när namnet sparas okritiskt i databasen.

## Lösningen — parametriserade frågor

Istället för att klistra in värdet i själva SQL-strängen skickar du det som en **parameter**. Databasmotorn vet då att värdet alltid är data, aldrig kod, oavsett vad det innehåller:

```java
String username = scanner.nextLine();

try (PreparedStatement ps = connection.prepareStatement("SELECT * FROM Users WHERE Username = ?")) {
    ps.setString(1, username);
    ResultSet rs = ps.executeQuery();
}
```

Skriver användaren `' OR '1'='1` nu, söks det bokstavligen efter en användare som heter `' OR '1'='1` — ingen match, ingen bugg. Parametern kan aldrig "läcka ut" ur sin roll som värde och bli en del av frågans struktur.

## En ORM skyddar dig automatiskt

Använder du en ORM som JPA/Hibernate (frågor mot en `EntityManager`) parametriseras frågorna åt dig:

```java
User user = em.createQuery("SELECT u FROM User u WHERE u.username = :username", User.class)
        .setParameter("username", username)
        .getSingleResult();
```

Du skriver fortfarande parametern själv (`:username`) i frågan, men värdet skickas alltid separat. Skyddet kommer på köpet, så länge du inte bygger frågesträngen av användarinput. ⚠️ JPA-exemplet är inte körbart här (ORM ligger utanför den här sidan) och är ej kontrollerat.

## Om du ändå måste bygga SQL dynamiskt

Ibland behöver du bygga en fråga dynamiskt (t.ex. valfria sökfilter). Bygg då strukturen dynamiskt, men **skicka fortfarande värdena som parametrar** — aldrig genom att klistra in dem i strängen:

Det här är hela demot, med både den sårbara och den säkra varianten samt en dynamisk fråga:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Injection {
    public static void main(String[] args) throws SQLException {
        try (Connection connection = DriverManager.getConnection("jdbc:sqlite::memory:");
             Statement setup = connection.createStatement()) {
            setup.executeUpdate("CREATE TABLE Users (Username TEXT, Department TEXT)");
            setup.executeUpdate("INSERT INTO Users VALUES ('anna', 'IT'), ('bo', 'Ekonomi'), ('cia', 'IT')");

            String username = "' OR '1'='1";   // det en angripare skriver in

            // Sårbart: strängkonkatenering
            String sql = "SELECT * FROM Users WHERE Username = '" + username + "'";
            System.out.println(sql);
            System.out.println("Sårbart antal träffar: " + count(connection.createStatement().executeQuery(sql)));

            // Säkert: parameter
            try (PreparedStatement ps = connection.prepareStatement("SELECT * FROM Users WHERE Username = ?")) {
                ps.setString(1, username);
                System.out.println("Parametriserat antal träffar: " + count(ps.executeQuery()));
            }

            // Dynamisk SQL där bara strukturen är dynamisk
            String department = "IT";
            StringBuilder dynamic = new StringBuilder("SELECT * FROM Users WHERE Username LIKE ?");
            if (department != null && !department.isEmpty()) {
                dynamic.append(" AND Department = ?");
            }
            try (PreparedStatement ps = connection.prepareStatement(dynamic.toString())) {
                ps.setString(1, "%a%");
                if (department != null && !department.isEmpty()) {
                    ps.setString(2, department);
                }
                System.out.println("Dynamiskt antal träffar: " + count(ps.executeQuery()));
            }
        }
    }

    static int count(ResultSet rs) throws SQLException {
        int n = 0;
        while (rs.next()) n++;
        return n;
    }
}
```

Utskrift:

```
SELECT * FROM Users WHERE Username = '' OR '1'='1'
Sårbart antal träffar: 3
Parametriserat antal träffar: 0
Dynamiskt antal träffar: 2
```

Den hopklistrade frågan returnerade **alla tre** användare. Den parametriserade fick noll träffar, för ingen heter `' OR '1'='1`. I den dynamiska varianten är bara strukturen dynamisk (`AND Department = ?` läggs till om det behövs), värdena är fortfarande parametrar.

Lita aldrig på ett textfält. Någon kommer att skriva något klurigt i det, förr eller senare.

## TL;DR

SQL injection uppstår när användarinput klistras in direkt i en SQL-sträng, vilket låter angriparen förvandla data till kod. Lösningen är alltid densamma: skicka användarinput som **parametrar** (`PreparedStatement.setString(...)` och liknande), aldrig genom strängkonkatenering — och använder du en ORM får du det skyddet i regel automatiskt.
