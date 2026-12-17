---
title: "CRUD-kodexempel"
description: "Färdiga kodexempel för Create, Read, Update och Delete med JDBC mot SQL-databaser."
parent: "SQL"
nav_order: 190
---

# CRUD-kodexempel

Färdiga mönster för de fyra grundläggande databasoperationerna med JDBC. Exemplen kör mot SQLite i minnet (`jdbc:sqlite::memory:`), så du kan prova dem utan att skapa någon fil.

---

## CREATE

```java
static void create(Connection conn, String name, String email) throws SQLException {
    try (PreparedStatement ps = conn.prepareStatement("INSERT INTO Customers (Name, Email) VALUES (?, ?)")) {
        ps.setString(1, name);
        ps.setString(2, email);
        ps.executeUpdate();
    }
}
```

---

## READ — alla

```java
static void readAll(Connection conn) throws SQLException {
    try (Statement s = conn.createStatement();
         ResultSet rs = s.executeQuery("SELECT CustomerId, Name, Email FROM Customers")) {
        while (rs.next()) {
            System.out.println(rs.getInt("CustomerId") + " " + rs.getString("Name") + " " + rs.getString("Email"));
        }
    }
}
```

---

## READ — filtrerad

```java
static void readFiltered(Connection conn) throws SQLException {
    String sql = "SELECT Name FROM Customers WHERE Email LIKE ? ORDER BY Name";
    try (PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, "%@example.com");
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                System.out.println("Filtrerad: " + rs.getString("Name"));
            }
        }
    }
}
```

---

## READ — med relationer

```java
static void readWithRelations(Connection conn) throws SQLException {
    String sql = """
            SELECT c.Name, o.Total
            FROM Customers c
            JOIN Orders o ON o.CustomerId = c.CustomerId
            ORDER BY c.Name, o.Total
            """;
    try (Statement s = conn.createStatement(); ResultSet rs = s.executeQuery(sql)) {
        while (rs.next()) {
            System.out.println(rs.getString("Name") + " har en order på " + rs.getInt("Total"));
        }
    }
}
```

Med JDBC är det du som skriver `JOIN`. En ORM hämtar relaterade objekt åt dig, men under huven blir det samma SQL.

---

## UPDATE

```java
static void update(Connection conn, int id, String newEmail) throws SQLException {
    try (PreparedStatement ps = conn.prepareStatement("UPDATE Customers SET Email = ? WHERE CustomerId = ?")) {
        ps.setString(1, newEmail);
        ps.setInt(2, id);
        int rows = ps.executeUpdate();
        System.out.println("Uppdaterade " + rows + " rad");
    }
}
```

---

## DELETE

```java
static void delete(Connection conn, int id) throws SQLException {
    try (Statement s = conn.createStatement()) { s.executeUpdate("DELETE FROM Orders WHERE CustomerId = " + id); }
    try (PreparedStatement ps = conn.prepareStatement("DELETE FROM Customers WHERE CustomerId = ?")) {
        ps.setInt(1, id);
        System.out.println("Raderade " + ps.executeUpdate() + " rad");
    }
}
```

Ordrarna raderas först eftersom de pekar på kunden (främmande nyckel). Ett `DELETE` på kunden först hade stoppats av [constraints](constraints.md) (om främmande nycklar är påslagna i databasen).

---

## Hela programmet

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Crud {
    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:sqlite::memory:")) {
            try (Statement s = conn.createStatement()) {
                s.executeUpdate("CREATE TABLE Customers (CustomerId INTEGER PRIMARY KEY AUTOINCREMENT, Name TEXT NOT NULL, Email TEXT NOT NULL)");
                s.executeUpdate("CREATE TABLE Orders (OrderId INTEGER PRIMARY KEY AUTOINCREMENT, CustomerId INTEGER NOT NULL REFERENCES Customers(CustomerId), Total INTEGER NOT NULL)");
            }
            create(conn, "Test", "test@example.com");
            create(conn, "Anna", "anna@example.com");
            try (Statement s = conn.createStatement()) {
                s.executeUpdate("INSERT INTO Orders (CustomerId, Total) VALUES (1, 250), (1, 99), (2, 40)");
            }
            readAll(conn);
            readFiltered(conn);
            readWithRelations(conn);
            update(conn, 1, "nyepost@example.com");
            delete(conn, 1);
            readAll(conn);
        }
    }

    // CREATE
    static void create(Connection conn, String name, String email) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement("INSERT INTO Customers (Name, Email) VALUES (?, ?)")) {
            ps.setString(1, name);
            ps.setString(2, email);
            ps.executeUpdate();
        }
    }

    // READ: alla
    static void readAll(Connection conn) throws SQLException {
        try (Statement s = conn.createStatement();
             ResultSet rs = s.executeQuery("SELECT CustomerId, Name, Email FROM Customers")) {
            while (rs.next()) {
                System.out.println(rs.getInt("CustomerId") + " " + rs.getString("Name") + " " + rs.getString("Email"));
            }
        }
    }

    // READ: filtrerad
    static void readFiltered(Connection conn) throws SQLException {
        String sql = "SELECT Name FROM Customers WHERE Email LIKE ? ORDER BY Name";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, "%@example.com");
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    System.out.println("Filtrerad: " + rs.getString("Name"));
                }
            }
        }
    }

    // READ: med relationer (JOIN)
    static void readWithRelations(Connection conn) throws SQLException {
        String sql = """
                SELECT c.Name, o.Total
                FROM Customers c
                JOIN Orders o ON o.CustomerId = c.CustomerId
                ORDER BY c.Name, o.Total
                """;
        try (Statement s = conn.createStatement(); ResultSet rs = s.executeQuery(sql)) {
            while (rs.next()) {
                System.out.println(rs.getString("Name") + " har en order på " + rs.getInt("Total"));
            }
        }
    }

    // UPDATE
    static void update(Connection conn, int id, String newEmail) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement("UPDATE Customers SET Email = ? WHERE CustomerId = ?")) {
            ps.setString(1, newEmail);
            ps.setInt(2, id);
            int rows = ps.executeUpdate();
            System.out.println("Uppdaterade " + rows + " rad");
        }
    }

    // DELETE
    static void delete(Connection conn, int id) throws SQLException {
        try (Statement s = conn.createStatement()) { s.executeUpdate("DELETE FROM Orders WHERE CustomerId = " + id); }
        try (PreparedStatement ps = conn.prepareStatement("DELETE FROM Customers WHERE CustomerId = ?")) {
            ps.setInt(1, id);
            System.out.println("Raderade " + ps.executeUpdate() + " rad");
        }
    }
}
```

Utskrift:

```
1 Test test@example.com
2 Anna anna@example.com
Filtrerad: Anna
Filtrerad: Test
Anna har en order på 40
Test har en order på 99
Test har en order på 250
Uppdaterade 1 rad
Raderade 1 rad
2 Anna anna@example.com
```

---

> **JDBC-mönstret:** öppna koppling → förbered en sats med `?` → sätt parametrar → kör → läs svaret. Använd `try-with-resources` så allt stängs, och använd alltid parametrar för värden från användaren.
