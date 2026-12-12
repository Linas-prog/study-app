# study.

Eine moderne, responsive Lernapp für Lernsets, Karteikarten und verschiedene Quizmodi.

## Start

```bash
python3 -m http.server 4173
```

Dann `http://localhost:4173` öffnen.

## Funktionen

- Lernsets und Fächer verwalten
- Karteikarten manuell oder aus Text erzeugen
- PDF- und Bilddateien über PDF.js und Tesseract.js importieren
- Karteikarten, Multiple Choice, Lückentext, Zuordnung, Richtig/Falsch und freie Antworten
- tägliches Lernziel und Fortschritt
- lokale Speicherung im Browser über `localStorage`

## Hinweis

Die automatische Kartenerstellung nutzt lokale Mustererkennung und ist keine KI-Auswertung. API-Schlüssel gehören nicht in die Datei `index.html`.
