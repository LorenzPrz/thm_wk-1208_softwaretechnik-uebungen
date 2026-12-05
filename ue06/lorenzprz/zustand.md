# Zustandsdiagramm eines Zeitfensters
 
```mermaid
stateDiagram-v2
    direction LR
    [*] --> angeboten : anlegen
 
    state "Zeitfenster angeboten" as angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [Stornieren 2 std. vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }
 
    angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
 
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```
 