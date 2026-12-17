---
title: Annotations och Reflection
description: "Du har redan använt @Override och @Test. Den här sidan förklarar mekaniken: en annotation är metadata, och reflection läser den vid körning."
parent: Objektorienterad programmering (OOP)
nav_order: 240
---

# Annotations och Reflection

Du har redan använt `@Override` och kanske `@Test` utan att nödvändigtvis veta hur de får effekt. Den här sidan förklarar mekaniken: en annotation är bara metadata, och det är **reflection** som läser metadatan vid körning och gör något med den. (I C# heter annotations *attribut*.)

## När du läst detta ska du kunna

- Använda en inbyggd annotation och förklara vad den faktiskt gör
- Skriva en egen annotation
- Läsa en annotation på ett fält med reflection
- Förklara varför ramverk som Jackson, JUnit, Spring och JPA bygger på det här

## Annotations du redan känner igen

```java
class Customer {
    @Override
    public String toString() { return "Customer"; }
}
```

I ramverk ser det ut så här (Jackson och Jakarta Validation används i andra kapitel):

```java
public class Kund {
    @Id
    private int id;

    @NotNull
    @Size(max = 100)
    private String namn;

    @JsonProperty("email_address")
    private String email;
}
```

En annotation i sig gör ingenting. `@NotNull` stoppar inte en ogiltig `Kund` från att skapas. Det som faktiskt validerar, mappar till en databaskolumn eller döper om ett JSON-fält är **en annan bit kod** (valideraren, JPA, Jackson) som läser annotationen via reflection och agerar på den. Ett undantag är `@Override`: den läser kompilatorn själv, vid kompilering.

## Reflection: läsa en typ vid körning

Reflection är förmågan att inspektera din egen kods struktur (klasser, fält, metoder, annotations) medan programmet körs, i stället för att bara skriva mot den vid kompilering.

```java
Class<?> type = Customer.class;
System.out.println(type.getSimpleName());   // Customer

for (Field f : type.getDeclaredFields()) {
    System.out.println(f.getName());
}
// id
// name
// phone
```

`Customer.class` ger dig ett `Class`-objekt: en beskrivning av klassen själv, inte en instans av den. Har du redan en instans ger `.getClass()` samma sak:

```java
Customer customer = new Customer();
Class<?> type = customer.getClass();
```

## Läsa annotations med reflection

```java
Field name = type.getDeclaredField("name");
MaxLength max = name.getAnnotation(MaxLength.class);

if (max != null) {
    System.out.println("Max längd: " + max.value());   // Max längd: 100
}
```

Det här är i princip vad JPA och valideringsramverken gör bakom kulisserna: går igenom varje fält, läser annotations och översätter dem till kolumner eller regler.

## Skriv din egen annotation

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@interface SwedishName {
    String value();
}
```

Två meta-annotations är viktiga:

- `@Retention(RetentionPolicy.RUNTIME)` gör att annotationen finns kvar när programmet körs. Utan den (standardvärdet är `CLASS`) syns den inte för reflection och `getAnnotation` ger `null`.
- `@Target` begränsar var den får sitta, här bara på fält.

```java
class Customer {
    @SwedishName("Kundnummer") private int id = 7;
    @SwedishName("Namn") @MaxLength(100) private String name = "Ada";
    private String phone;
}
```

```java
for (Field f : Customer.class.getDeclaredFields()) {
    SwedishName sn = f.getAnnotation(SwedishName.class);
    System.out.println(sn != null ? sn.value() : f.getName());
}
```

```
Kundnummer
Namn
phone
```

Ett riktigt användningsfall: generera formulärlabels eller exportrubriker på svenska utifrån klassens fält, utan att duplicera namnen någon annanstans.

## Varför det här ligger under huven på så mycket

| Bibliotek | Använder reflection + annotations för |
|---|---|
| JPA / Hibernate | Bygga databasschema från `@Id`, `@Column` och liknande |
| Jackson | Avgöra fältnamn (`@JsonProperty`), vad som ska ignoreras (`@JsonIgnore`) |
| JUnit | Hitta metoder märkta med `@Test` och köra dem |
| Spring | Hitta `@Component`, `@GetMapping` och koppla ihop programmet |

Utan reflection skulle varje bibliotek behöva en egen konfigurationsfil per klass, i stället för att bara läsa metadata direkt från klassen.

## Prestandanotis

Reflection är långsammare än direkt kod. Att slå upp fält och annotations vid varje anrop kostar. Ramverken gör därför den dyra analysen **en gång** (till exempel vid uppstart) och cachar resultatet. Skriver du egen kod som använder reflection tungt, tänk likadant.

En annotation är en post-it på koden. Lappen gör inget förrän någon läser den.

## Skapa objekt och anropa metoder utan att känna klassen

Reflection kan också skapa objekt och anropa metoder via namnet:

```java
Class<?> type = Customer.class;
Object obj = type.getDeclaredConstructor().newInstance();   // new Customer(), via typen

type.getMethod("setName", String.class).invoke(obj, "Grace");   // obj.setName("Grace")
System.out.println(type.getMethod("getName").invoke(obj));      // Grace
```

Skriver du fel namn, till exempel `getDeclaredField("nmae")`, kastar Java ett `NoSuchFieldException: nmae`, men först när koden körs. Med `customer.nmae` hade kompilatorn stoppat dig. Det är priset: reflection går förbi kompilatorns kontroller. Vill du nå ett `private` fält måste du dessutom ropa `f.setAccessible(true)` först.

### En metod som fungerar på vilken klass som helst

Eftersom allt ärver från `Object` kan en metod som tar `Object` använda reflection mot alla typer. Här ett litet felsökningsverktyg:

```java
static String toDebugString(Object obj) throws IllegalAccessException {
    var sb = new StringBuilder();
    for (Field f : obj.getClass().getDeclaredFields()) {
        f.setAccessible(true);
        if (!sb.isEmpty()) sb.append(", ");
        Object v = f.get(obj);
        sb.append(f.getName()).append(" = ").append(v == null ? "saknas" : v);
    }
    return sb.toString();
}

System.out.println(toDebugString(obj));   // id = 7, name = Grace, phone = saknas
```

Metoden skriver ut det som finns, utan att känna klassen i förväg. Använd reflection när typen är okänd i förväg, inte när du kan skriva `new`.

## TL;DR

En annotation är metadata som i sig inte gör något. Det är kod som läser den via reflection (`getAnnotation`, `getDeclaredFields`, `Customer.class`) som ger den effekt. Egna annotations behöver `@Retention(RetentionPolicy.RUNTIME)` för att synas vid körning. Det är den mekaniken som gör att JPA, Jackson, JUnit och Spring kan förstå dina klasser bara genom att titta på dem.
