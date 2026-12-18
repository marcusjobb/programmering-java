---
title: Edifact med XML
description: "Samma affärsmeddelanden som i Edifact grundform, men som XML: skriv, läs och summera fakturor och betalningar med javax.xml och DOM."
author: Marcus Ackre Medina
parent: Filhantering
nav_order: 150
---
# Edifact med XML

Batman har köpt en Batmobil och vill ha en faktura. Den ska inte se ut som någon somnat på tangentbordet, den ska gå att läsa. Då kläs samma sorts affärsmeddelande i XML: taggar i stället för `+` och `'`. Grundformen finns i [Edifact grundform](edifact-default.md), och XML som format förklaras i [XML](xml.md).

## TL;DR

Vi modellerar fakturor och betalningar som `record`-typer och översätter dem till och från XML med DOM-trädet i `javax.xml` och `org.w3c.dom`. Det följer med JDK:n, så ingen extra dependency behövs. Det ger filer som både människor och system kan läsa.

## När du läst detta ska du kunna

- Beskriva en faktura och en betalning som XML.
- Skriva en `record` till en XML-fil och läsa tillbaka den.
- Läsa fält ur XML och kasta ett tydligt fel när något saknas.
- Summera flera fakturor ur samma fil.

## Så ser det ut

En faktura till Jimmy Olsen på tre kameralinser:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<EDIFACT>
  <INVOICE>
    <CUSTOMER>Jimmy Olsen</CUSTOMER>
    <ITEM>CameraLenses</ITEM>
    <QUANTITY>3</QUANTITY>
    <PRICE>300</PRICE>
    <TOTAL>900</TOTAL>
  </INVOICE>
</EDIFACT>
```

Och en betalning till Peter Parker för bilder på Spindelmannen:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<EDIFACT>
  <PAYMENT>
    <PAYEE>Peter Parker</PAYEE>
    <PAYER>Daily Bugle</PAYER>
    <DESCRIPTION>Photos on Spindelmannen</DESCRIPTION>
    <AMOUNT>2000</AMOUNT>
    <CURRENCY>USD</CURRENCY>
    <DATE>2023-08-10</DATE>
  </PAYMENT>
</EDIFACT>
```

| Tag | Beskrivning |
|-----|-------------|
| `AMOUNT` | Beloppet som ska betalas |
| `CURRENCY` | Valutan |
| `CUSTOMER` | Namnet på kunden |
| `DATE` | Datum för betalningen |
| `DESCRIPTION` | Beskrivning av betalningen |
| `ITEM` | Namnet på produkten |
| `PAYEE` | Den som ska få pengarna |
| `PAYER` | Den som betalar |
| `PRICE` | Priset per produkt |
| `QUANTITY` | Antal produkter |
| `TOTAL` | Totala kostnaden |

## Modellen

Fakturans total behöver vi inte lagra, den räknas ut. Datumet är ett `LocalDate`, eftersom klockslag inte hör hemma på en betalning. Belopp är `BigDecimal`.

```java
import java.math.BigDecimal;
import java.time.LocalDate;

public record Invoice(String customer, String item, int quantity, BigDecimal price) {
    public BigDecimal total() {
        return price.multiply(BigDecimal.valueOf(quantity));
    }
}

public record Payment(String payee, String payer, String description,
                      BigDecimal amount, String currency, LocalDate date) { }
```

## Skriva XML

DOM bygger trädet i minnet: ett `Document` skapar `Element` som vi hänger in under varandra. Det är mer ordrikt än i många andra språk, så vi gömmer det bakom en liten hjälpmetod `add`.

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import javax.xml.parsers.DocumentBuilderFactory;

public class EdifactXml {

    public static Document toXml(Invoice invoice) throws Exception {
        Document doc = DocumentBuilderFactory.newInstance().newDocumentBuilder().newDocument();
        Element root = doc.createElement("EDIFACT");
        doc.appendChild(root);

        Element inv = add(doc, root, "INVOICE", null);
        add(doc, inv, "CUSTOMER", invoice.customer());
        add(doc, inv, "ITEM", invoice.item());
        add(doc, inv, "QUANTITY", String.valueOf(invoice.quantity()));
        add(doc, inv, "PRICE", invoice.price().toPlainString());
        add(doc, inv, "TOTAL", invoice.total().toPlainString());
        return doc;
    }

    public static Document toXml(Payment payment) throws Exception {
        Document doc = DocumentBuilderFactory.newInstance().newDocumentBuilder().newDocument();
        Element root = doc.createElement("EDIFACT");
        doc.appendChild(root);

        Element pay = add(doc, root, "PAYMENT", null);
        add(doc, pay, "PAYEE", payment.payee());
        add(doc, pay, "PAYER", payment.payer());
        add(doc, pay, "DESCRIPTION", payment.description());
        add(doc, pay, "AMOUNT", payment.amount().toPlainString());
        add(doc, pay, "CURRENCY", payment.currency());
        add(doc, pay, "DATE", payment.date().toString());   // 2023-08-10
        return doc;
    }

    private static Element add(Document doc, Element parent, String name, String value) {
        Element child = doc.createElement(name);
        if (value != null) {
            child.setTextContent(value);
        }
        parent.appendChild(child);
        return child;
    }
    // ... läs- och spara-metoderna kommer nedan
}
```

Att skriva trädet till en fil görs med en `Transformer`. `INDENT` ger den läsbara, indragna formen:

```java
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import java.nio.file.Path;

public static void save(Document doc, Path path) throws Exception {
    Transformer t = TransformerFactory.newInstance().newTransformer();
    t.setOutputProperty(OutputKeys.INDENT, "yes");
    t.setOutputProperty(OutputKeys.ENCODING, "UTF-8");
    t.transform(new DOMSource(doc), new StreamResult(path.toFile()));
}
```

## Läsa XML

Ett fält som saknas ska ge ett fel som säger vilket fält det var, inte en `NullPointerException` långt senare. `getElementsByTagName` returnerar en lista som kan vara tom, så vi kontrollerar den.

```java
import org.w3c.dom.NodeList;
import java.time.LocalDate;

public static Document load(Path path) throws Exception {
    return DocumentBuilderFactory.newInstance().newDocumentBuilder().parse(path.toFile());
}

public static Invoice invoiceFrom(Document doc) {
    Element e = first(doc.getDocumentElement(), "INVOICE");
    return new Invoice(
            text(e, "CUSTOMER"), text(e, "ITEM"),
            Integer.parseInt(text(e, "QUANTITY")),
            new BigDecimal(text(e, "PRICE")));
}

public static Payment paymentFrom(Document doc) {
    Element e = first(doc.getDocumentElement(), "PAYMENT");
    return new Payment(
            text(e, "PAYEE"), text(e, "PAYER"), text(e, "DESCRIPTION"),
            new BigDecimal(text(e, "AMOUNT")), text(e, "CURRENCY"),
            LocalDate.parse(text(e, "DATE")));
}

private static Element first(Element parent, String name) {
    NodeList list = parent.getElementsByTagName(name);
    if (list.getLength() == 0) {
        throw new IllegalArgumentException("Hittar ingen " + name);
    }
    return (Element) list.item(0);
}

private static String text(Element parent, String name) {
    NodeList list = parent.getElementsByTagName(name);
    if (list.getLength() == 0) {
        throw new IllegalArgumentException("Fältet " + name + " saknas");
    }
    return list.item(0).getTextContent();
}
```

`LocalDate.parse` förstår ISO-formatet `2023-08-10` direkt, så vi behöver ingen formatmall.

## Prova

```java
List<Invoice> invoices = List.of(
        new Invoice("Batman", "Batmobil", 1, new BigDecimal("1000000")),
        new Invoice("Lex Luthor", "Green Kryptonit", 1, new BigDecimal("5000")),
        new Invoice("Jimmy Olsen", "CameraLenses", 3, new BigDecimal("300")));

for (Invoice invoice : invoices) {
    Path path = Path.of("faktura-" + invoice.customer().replace(' ', '-').toLowerCase() + ".xml");
    EdifactXml.save(EdifactXml.toXml(invoice), path);
    Invoice back = EdifactXml.invoiceFrom(EdifactXml.load(path));
    System.out.println(path + ": total=" + back.total() + " lika=" + invoice.equals(back));
}
```

Utskrift:

```plaintext
faktura-batman.xml: total=1000000 lika=true
faktura-lex-luthor.xml: total=5000 lika=true
faktura-jimmy-olsen.xml: total=900 lika=true
```

Och här är filen som Jimmy Olsens faktura blev:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<EDIFACT>
    <INVOICE>
        <CUSTOMER>Jimmy Olsen</CUSTOMER>
        <ITEM>CameraLenses</ITEM>
        <QUANTITY>3</QUANTITY>
        <PRICE>300</PRICE>
        <TOTAL>900</TOTAL>
    </INVOICE>
</EDIFACT>
```

Summera alla fakturor gör du genom att läsa tillbaka dem och lägga ihop `total()`:

```java
BigDecimal sum = BigDecimal.ZERO;
for (Invoice i : invoices) {
    sum = sum.add(EdifactXml.invoiceFrom(EdifactXml.toXml(i)).total());
}
System.out.println("Summa alla fakturor: " + sum);   // 1005900
```

En faktura utan `ITEM` ger `Fel: Fältet ITEM saknas`.

## Bibliotek

För riktiga Edifact-filer, med rubriksegment och alla regler, finns färdiga Java-bibliotek. Här tolkar vi bara vår egen förenklade XML, och det räcker gott för att se principen. Verifiera bibliotek själv mot dokumentationen innan du väljer ett.

## Slutsats

Att kombinera Edifact och XML ger meddelanden som går att läsa. Ser koden lång ut? Ta en klass i taget, det är samma sak som upprepas med olika namn. Byt gärna Batmobilen mot något du själv hade skickat faktura på.

## Obligatorisk dad joke

Varför gillade programmeraren XML så mycket? För att han kunde märka upp allt han ville!
