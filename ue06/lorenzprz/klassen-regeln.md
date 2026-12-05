# Klassendiagramm des Terminplaners (nach meinen Regeln)

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md) und den Regeln
aus [`vergleich.md`](vergleich.md#meine-regeln-für-datenmodelle).

```mermaid
classDiagram
    class Person {
        <<abstract>>
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
        titel : Titel
    }

    class Studierende {
        studiengang : Studiengang
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    class Sprechstunde {
        datum : Datum
        beginn : Uhrzeit
        ende : Uhrzeit
        ort : Ort
    }

    class Zeitfenster

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Anliegen
    }

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
