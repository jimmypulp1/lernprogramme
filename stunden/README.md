# Stunden-Tafeln

Die digitale Tafel (`tafel/index.html`) kann vorbereitete Stunden laden:

    https://jimmypulp1.github.io/lernprogramme/tafel/?s=<klasse>/<ordner>

Übersicht aller Stunden: `https://jimmypulp1.github.io/lernprogramme/stunden/`

## Datenschutz (Repo ist öffentlich!)

- Keine Schülernamen, Noten, Bewertungen, Fotos von Schülerinnen und Schülern oder andere personenbezogene Daten.
- Bilder nur, wenn sie selbst erstellt oder frei nutzbar sind.

## Ordner

    stunden/
      stunden.json                 ← Übersicht (Manifest), bei jeder neuen Stunde ergänzen
      <klasse>/
        klasse.json                ← Voreinstellungen der Lerngruppe
        vorlage/stunde.json        ← Startpunkt für neue Stunden dieser Lerngruppe
        <JJJJ-MM-TT-thema>/
          stunde.json
          bild.jpg                 ← optionale Bilder, nur Buchstaben, Ziffern, . _ -

Ordnernamen: nur Kleinbuchstaben, Ziffern und Bindestriche (keine Umlaute: ae, oe, ue, ss).

Lerngruppen: `5-deutsch` (Deutsch 5), `7b` (Deutsch 7b), `9b-deutsch`, `10c` (Deutsch), `9b-chemie`, `wpu` (WPU NaWi), `chemie-gk`, `chemie-lk`.

## klasse.json

```json
{ "name": "Chemie LK", "fach": "Chemie", "hintergrund": "green", "schueler": 22, "gleichungen": ["…"] }
```

`schueler` (optional, nur die Anzahl) setzt Zufallszahl und Gruppen-Generator vor.

## stunde.json

Alle Positionen und Größen in **Prozent der Tafelbreite (x, b) bzw. -höhe (y, h)**, 0–100. Die Tafel passt sich so an Beamer und iPad an.

```json
{
  "titel": "Verbrennung von Magnesium",
  "datum": "2026-12-16",
  "hintergrund": "green",
  "seiten": [
    { "elemente": [
      { "typ": "text", "x": 4, "y": 5, "text": "Überschrift\nzweite Zeile", "groesse": "riesig", "farbe": "gelb" },
      { "typ": "notiz", "x": 4, "y": 34, "b": 30, "h": 26, "farbe": "blau", "text": "Haftnotiz" },
      { "typ": "rechteck", "von": [4, 26], "bis": [47, 86], "farbe": "weiss", "staerke": 1 },
      { "typ": "bild", "datei": "versuch.jpg", "x": 50, "y": 20, "b": 40 }
    ]}
  ],
  "gleichungen": ["Mg + O2 -> MgO"],
  "start": { "timer_min": 5, "fenster": ["timer"], "pse": 12 }
}
```

### Elemente

| typ | Felder |
|---|---|
| `text` | `x`, `y` (linke obere Ecke), `text` (`\n` = neue Zeile, Unicode-Tief-/Hochzahlen wie H₂O, Mg²⁺, e⁻ verwenden), `groesse`: `klein` · `mittel` · `gross` · `riesig`, `farbe` |
| `notiz` | `x`, `y`, `b`, `h`, `text`, `farbe`: `gelb` · `orange` · `rosa` · `blau` · `gruen`. Notizen liegen **über** dem Tafelbild – damit lässt sich etwas verdecken und in der Stunde durch Wegziehen aufdecken. |
| `linie`, `pfeil`, `rechteck`, `ellipse` | `von: [x, y]`, `bis: [x, y]`, `farbe`, `staerke` 1–4 |
| `bild` | `datei` (im Stundenordner), `x`, `y`, `b` (Breite; Höhe ergibt sich) |

Farben für Text und Formen: `weiss`, `gelb`, `rot`, `blau`, `gruen`, `orange` (auf heller Tafel werden sie automatisch passend umgesetzt; `weiss` wird dort schwarz).

Hintergründe: `green`, `black`, `white`, `grid`, `lines`.

### start (alles optional)

| Feld | Wirkung |
|---|---|
| `fenster` | Fenster, die beim Öffnen offen sind: `timer`, `uhr`, `zufall`, `ampel`, `pse`, `sounds`, `gruppen`, `gleichung` |
| `timer_min` | Timer vorstellen (Minuten) |
| `pse` | Element im Periodensystem vorauswählen (Ordnungszahl) |
| `gleichung` | Reaktionsgleichung im Ausgleich-Fenster vorladen; sonst die erste aus `gleichungen` |
| `schueler`, `gruppen_je` | Zufallszahl/Gruppen-Generator vorstellen (nur Anzahlen!) |
| `werkzeug` | Startwerkzeug: `pen`, `marker`, `text`, `eraser`, `line`, `arrow`, `rect`, `ellipse` |
| `lineal`, `geodreieck` | `true` blendet das Instrument ein |

### effekt (optional, auf oberster Ebene)

`"effekt": "schnee"` lässt den Schnee beim Laden der Stunde gleich rieseln (hinter dem Tafelbild, unter der Schrift). Der ❄-Knopf unten links ist auf jeder Tafel vorhanden, auch ohne Stunde, und schaltet den Schnee ein und aus. Bei „Bewegung reduzieren“ im Betriebssystem startet der Schnee nicht von selbst.

`gleichungen` (Liste) wird vorne in die Auswahl im Gleichungs-Fenster eingefügt. Format: `Fe + O2 -> Fe2O3`, Klammern erlaubt.

## Neue Lerngruppe anlegen

1. Ordner `stunden/<id>/` anlegen. `id`: Kleinbuchstaben, Ziffern, Bindestriche, eindeutig; bei Kursen mit Fach (z. B. `8a-chemie`, `deutsch-ef`). Gibt es die id schon (z. B. vom Vorjahr), Schuljahr anhängen: `7b-2027`.
2. `klasse.json`: `{ "name": "Deutsch 8a", "fach": "Deutsch", "hintergrund": "green" }` (optional `schueler` als Anzahl).
3. `vorlage/stunde.json`: Vorlage einer anderen Lerngruppe desselben Fachs kopieren (Titel anpassen).
4. In `stunden/stunden.json` unter `klassen` eintragen: `{ "id": "8a", "name": "Deutsch 8a", "stunden": [] }`.
5. Liste der Lerngruppen oben in dieser Datei ergänzen.

**Lerngruppe abgeben:** In `stunden.json` bei der Klasse `"archiv": true` setzen. Sie erscheint dann eingeklappt im Archiv der Übersicht; Ordner und Links bleiben erhalten.

## Neue Stunde anlegen

1. `stunden/<klasse>/vorlage/stunde.json` (oder eine ähnliche frühere Stunde) in einen neuen Ordner `JJJJ-MM-TT-thema` kopieren und anpassen.
2. Eintrag in `stunden/stunden.json` bei der Klasse ergänzen: `{ "ordner": "...", "titel": "...", "datum": "JJJJ-MM-TT" }`.
3. Committen, pushen, nach 1–2 Minuten den Link testen.
