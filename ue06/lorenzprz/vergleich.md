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

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | im Use-Case „Zeitfenster buchen“ | nur in Aktionsnamen: „Freie Zeitfenster anzeigen“, „Zeitfenster auswählen …“, „Prüfen, ob das Zeitfenster noch frei ist“, „Zeitfenster als gebucht vermerken“ | Klasse `Zeitfenster` | Oberzustand „Zeitfenster angeboten“ |
| Sprechstunde | nur im Namen der Use-Cases „Sprechstunde anlegen“ und „Sprechstunde absagen“ | Aktion „Sprechstunde auswählen“ | Klasse `Sprechstunde` | Ereignis „Sprechstunde absagen“ am Übergang |
| Lehrperson | Akteur „Lehrende“; Use-Case „Benachrichtigt die Lehrperson.“ | Aktion „Lehrperson benachrichtigen“ (keine Bahn) | Klasse `Lehrperson`, Unterklasse von `Person` | — |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse `Studierende`, Unterklasse von `Person` | — |
| Buchung | Use-Cases „Zeitfenster buchen“, „Buchung stornieren“, „Buchung als iCal-Datei herunterladen“ | Aktion „Buchung eintragen“ | Klasse `Buchung` | Zustand `gebucht`; Ereignisse „buchen“ und „stornieren“ |
| Anmeldung | Use-Case „Anmelden“; Akteur „Anmeldedienst des Rechenzentrums“ | Aktion „Mit Hochschulkonto anmelden“ in der Bahn 

### Wo passt es nicht zusammen?

- **Namen:** Die Lehrperson heißt im Use-Case-Diagramm „Lehrende“, sonst „Lehrperson“. Die Studierenden heißen im Aktivitätsdiagramm „Student“, sonst „Studierende“.
- **Warteliste:** Der Use-Case „Auf Warteliste setzen“ hat sonst nirgends eine Entsprechung. Im Aktivitätsdiagramm fehlt der Fall „ausgebucht“, im Klassendiagramm gibt es keine Warteliste, im Zustandsdiagramm keinen Zustand dafür. Die Daten der Warteliste hätten keinen Ort.
- **Stornieren:** Die Frist von zwei Stunden steht nur im Zustandsdiagramm. Im Use-Case „Buchung stornieren“ und im Klassendiagramm kommt sie nicht vor.
- **Anmeldedienst:** Er ist im Use-Case-Diagramm ein Akteur, im Aktivitätsdiagramm fehlt er. Dort meldet sich die Studentin nur an.
- **Absagen:** Im Zustandsdiagramm wirkt die Absage der Sprechstunde auf jedes Zeitfenster. Die Klasse `Sprechstunde` hat keinen Zustand „abgesagt“.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 17 in 5 Dateien (Use-Case 3, Aktivität 6, Klassen 3, klassen-regeln 3, Zustand 2). Mit Beschreibung 1 bis 4 in `fall.md` kommen 18 Stellen in 1 Datei dazu, zusammen 35 Stellen in 6 Dateien.