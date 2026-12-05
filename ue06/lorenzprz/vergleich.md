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

Der Agent hat es genau so gemacht wie ich.

**Die Änderung um die Warteliste:** 

Der Agent hat die Änderungsforderung korrekt umgesetzt und der Weg über die Warteliste endet in einem Endknoten

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 
Das Sekretariat steht jetzt mit 1..* am Lehrperson-Ende, vorher mit 0..*. Das ist der einzige Unterschied zwischen beiden Diagrammen.

Was sich nicht verändert hat: Alles andere war schon ohne Regeln richtig, nämlich fachliche Typen, keine id, nichts Erfundenes und die Komposition. Daran sieht man nichts, denn dort gab es nichts zu beheben.
Regel 6 habe ich genau auf das Wort "mehrere" zugeschnitten.

### Meine Regeln für Datenmodelle

1. Lege für jeden Gegenstand, den die Beschreibung nennt, genau eine Klasse an. Klassennamen stehen im Singular.
2. Nimm nur Attribute auf, die in der Beschreibung stehen, und setze jedes in die Klasse, zu der es gehört. Erfinde keine Attribute, Klassen oder Operationen. Ein Datenmodell hat keine Operationen. Eine Klasse ohne genannte Attribute bleibt leer.
3. Verwende keine künstlichen Schlüssel wie `id` oder `nummer`. Ein Schlüssel kommt nur ins Modell, wenn die Beschreibung ihn nennt, wie die Kennung.
4. Gib jedem Attribut einen fachlichen Datentyp, der benennt, was der Wert ist, zum Beispiel `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Raum`. Verwende nie `string`, `int`, `date` oder ähnliche technische Typen.
5. Wenn mehrere Klassen dieselben Attribute haben und eine davon etwas "zusätzlich" führt, lege eine gemeinsame Oberklasse für das Gemeinsame an und lasse die Unterklassen nur das Zusätzliche tragen (Generalisierung).
6. Schreibe an beide Enden jeder Assoziation eine Multiplizität und lies die Assoziation in beide Richtungen. Übersetze den Wortlaut so:
   - "genau einer" wird `1`
   - "höchstens einer" wird `0..1`
   - "beliebig viele" wird `0..*`
   - "mindestens einem" und "mehrere" werden `1..*`
7. Zeichne eine Komposition, wenn ein Teil zu genau einem Ganzen gehört und mit ihm gelöscht wird ("wird mit ihr gelöscht", "besteht aus"). Die Raute steht am Ganzen, und dort steht die Multiplizität `1`. Ohne einen solchen Hinweis in der Beschreibung zeichnest du eine einfache Assoziation.
8. Benenne jede Assoziation mit einem Verb in Leserichtung, zum Beispiel "bietet an" oder "besteht aus".
9. Prüfe zum Schluss Satz für Satz: Jede Aussage der Beschreibung muss im Diagramm vorkommen, und im Diagramm darf nichts stehen, was die Beschreibung nicht sagt.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Der Guard `[Stornieren 2 std. vor Beginn]` gibt "nur bis zwei Stunden vor Beginn" nicht richtig wieder | berechtigt | Er nennt einen Zeitpunkt statt des Zeitraums "bis" zur Grenze, wie ihn Beschreibung 4 verlangt. |
| Der Klammerinhalt ist keine boolesche Bedingung | berechtigt | Er wiederholt das Ereignis und kann nicht wahr oder falsch sein, ein Guard muss sich aber auswerten lassen. |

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
