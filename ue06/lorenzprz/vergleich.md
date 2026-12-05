# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm
Was mir direkt auffällt ist, dass der Agent die Benachrichtigungen und die zeitlichen Angaben außerhahld des Terminplaners dargestellt hat.
Außerdem stellt er eine direkt Verbindung vom Studierenden zu "Auf Warteliste setzen" was bei mir nur als extend festgehalten war.
Bei mir habe ich zudem das Use-Case "iCal-Datei herunterladen" vergessen.
Include sind gleich dargestellt wie bei mir, aber beim extend hat der Agent den Erweiterungspunkt vergessen.
Das Rechenzentrum wurde als Akteur dargestellt. 

**Meine Korrektur in `usecase.puml`:** 

Jeweilige Akteure benachrichtigen als eigenes Use-Case und mit includ verbindung, "UCAbsagen ..> UCBenachStud : <<includ>>" und
UCStornieren ..> UCBenachLehr : <<includ>>.
Die jeweiligen "note bottumm" entfernt.
Die direkte Verbindung von Studierendem zu "Auf Warteliste setzen" entfernt. 
Den Erweiterungspunkt und die Bedingung ergänz "note on link
  Bedingung: Sprechstunde ausgebucht
  (Erweiterungspunkt: ausgebucht)
end note".


## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- …

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
