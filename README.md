<h1 align="center">NIGIN · Hauswelt</h1>

<p align="center"><b><a href="https://marcohost33-maker.github.io/nigin-hauswelt/Nigin_Haus_v1_16_9.html">▶ Im Browser spielen</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/marcohost33-maker/nigin-hauswelt/releases/download/v1.16.9/NIGIN_Hauswelt_v1_16_9.zip">⬇ Paket (ZIP) herunterladen</a></b> &nbsp;·&nbsp; Version 1.16.9</p>
<p align="center"><sub>Zwei Dateien · läuft offline · ohne Konto · die Welt sendet keine Daten</sub></p>

<p align="center"><img src="docs/screenshot.png" width="720" alt="Bildschirmfoto aus der Hauswelt in der Hausansicht: das weisse Atelierhaus mit grünem Satteldach und Kamin, davor zwei Gartenbeete mit Blumen und ein Plattenweg, rechts runde Bäume. Oben die Ansichtswahl Ego, Folgen, Haus und der Knopf zur Aarewelt, rechts die Steuerungsübersicht, unten Knöpfe für Tageszeit, Dach, Qualität, Speichern und Laden."></p>

| Datei | Inhalt | Spielen | Download |
|---|---|---|---|
| **Hauswelt** | das Atelierhaus mit Gartenterrasse | [▶ spielen](https://marcohost33-maker.github.io/nigin-hauswelt/Nigin_Haus_v1_16_9.html) | [⬇ HTML](https://github.com/marcohost33-maker/nigin-hauswelt/releases/download/v1.16.9/Nigin_Haus_v1_16_9.html) |
| **Aarewelt** | die Skizzenwelt am Fluss, direkt aus dem Haus erreichbar | [▶ spielen](https://marcohost33-maker.github.io/nigin-hauswelt/Nigin_Aare_v1_16_9.html) | [⬇ HTML](https://github.com/marcohost33-maker/nigin-hauswelt/releases/download/v1.16.9/Nigin_Aare_v1_16_9.html) |

Für offline: das **[Paket NIGIN_Hauswelt_v1_16_9.zip](https://github.com/marcohost33-maker/nigin-hauswelt/releases/download/v1.16.9/NIGIN_Hauswelt_v1_16_9.zip)** laden und entpacken. Beide Dateien müssen im selben Ordner liegen, damit der Weg zwischen den Welten funktioniert. Auf Android öffnet Chrome heruntergeladene Dateien so, dass dieser Weg nicht zuverlässig klappt: dort jede Welt einzeln öffnen oder über *Im Browser spielen* spielen.

Das **Atelierhaus** ist Nigins erster Ort: ein ruhiger Raum zum Erkunden, mit Gartenterrasse, Tageszeit und abnehmbarem Dach. Von dort führt ein Weg in die **Aarewelt**, eine frei modellierte Skizzenwelt am Fluss mit Kraftwerk, Vogelinsel, Gärten, Uferweg und Fussbrücke. Beide Dateien gehören zusammen und verlinken einander. Deshalb liegen sie im Download als Paar vor.

*English summary:* Nigin's first place is a quiet studio house with a garden terrace, time of day and a removable roof; a path leads to the Aare world, a freely modelled sketch of a river landscape. Both are single HTML files that run offline, need no account and send no data; keep them in the same folder so the path between them works. The game texts are in German.

## So startest du

1. **Direkt im Browser:** oben auf *Im Browser spielen* klicken. Fertig.
2. **Offline:** *Paket (ZIP) herunterladen* und entpacken, dann die Datei mit Chrome, Edge, Firefox oder Safari öffnen. Es ist keine Installation nötig, nur JavaScript muss aktiv sein.
   - Auf iPhone und iPad zeigt die Vorschau der Dateien-App kein JavaScript. Die Datei dort über *Teilen* in einem Browser öffnen.

## Bedienung

| Aktion | Tastatur | Maus / Touch | Gamepad |
|---|---|---|---|
| Bewegen | **W A S D** oder Pfeiltasten | Joystick links; oder *Tipp-Steuerung* | linker Stick |
| Umsehen | – | Maus ziehen (in der Ego-Ansicht der Hauswelt bindet ein Klick die Maus); Blickfeld | rechter Stick |
| Schneller | **Shift** | – | LB (linke Schultertaste) |
| Interagieren (Haus) · erkunden (Aare) | **E**, im Haus auch **Leertaste** | Aktionsknopf | A (untere Taste) |
| Ansicht wechseln | **1 / 2 / 3**: Ego, Folgen, Haus bzw. Drohne | Ansichtsknöpfe | Y (obere Taste) schaltet weiter |
| Karte | **M** | Knopf *Karte* | X (linke Taste) |
| Zoom | – | Mausrad (nicht in der Ego-Ansicht) | – |
| Vollbild | **F** | Knopf **⛶** | – |
| Schliessen | **Esc**: Maus freigeben, Hilfe (Haus), offene Fenster (Aare), Tipp-Steuerung | Knopf im Fenster | B (rechte Taste): Karte (Haus), offene Fenster (Aare) |
| Welt betreten | – | Knopf *Welt betreten* | A oder Start |

Nur in der Hauswelt: **R** Dach an/aus, **H** Hilfe, **F3** Diagnose. Nur in der Aarewelt: **H** Rundgang, **G** Geländeinformation, **U** zurück zum letzten Standort, **P** Leistungsanzeige.
Das Gamepad wirkt, wenn der Browser es mit der Standardbelegung meldet. Auf dem Handy liegt der Spielstand-Export ganz oben im Dialog **?**.

## Barrierefreiheit

- **Reduzierte Bewegung:** Meldet das System „Bewegung reduzieren“, schalten beide Welten Animationen und Übergänge der Oberfläche ab.
- **Sichtbarer Fokus:** Knöpfe und Links zeigen beim Bedienen mit der Tastatur einen deutlichen Fokusrahmen; im Hilfedialog der Hauswelt bleibt der Tastaturfokus innerhalb des Dialogs.
- **Zielgrössen:** Die Touch-Knöpfe sind im Code auf mindestens 44 px angelegt; auf echten Geräten ist das noch nicht nachgemessen.
- **Ohne Ziehgesten:** Die *Tipp-Steuerung* bewegt Nigin und den Blick per Antippen einzelner Knöpfe.
- **Pause bei Tab-Wechsel:** Ist der Tab verborgen, hält die Darstellung an und gedrückte Tasten, Joysticks und Gamepad werden losgelassen.
- **Ohne WebGL:** Beide Dateien zeigen dann eine schematische 2D-Ersatzansicht mit Steuerung.
- **Noch nicht:** Tasten umbelegen, Textgrösse einstellen.

## Was es ist und was (noch) nicht

- Die Aarewelt ist an Aarau angelehnt, aber frei modelliert und nicht vermessungstreu; es sind keine Geodaten eingebaut. Eigene Geodaten lassen sich lokal importieren und bleiben nur im Arbeitsspeicher.
- Grundlage für ein späteres, grösseres Simulationsspiel; braucht einen Browser mit WebGL.
- Die Handy-Bedienung ist im Browser-Emulator geprüft, auf echten Android- und iOS-Geräten noch nicht systematisch.

## Datenschutz

- Die Welt läuft vollständig lokal; die Datei lädt nichts nach und baut von sich aus keine Netzwerkverbindungen auf.
- Beim Spielen über *Im Browser spielen* liefert GitHub Pages die Datei aus und verarbeitet dabei, wie jeder Webserver, Zugriffsdaten (etwa die IP-Adresse). Mit der heruntergeladenen Datei entfällt auch das.
- Speichern und Laden laufen über eine Datei, die du selbst exportierst und wieder importierst. Es gibt keinen Browserspeicher.
- Keine Konten, keine Cookies, keine Analyse oder Werbung.

## Prüfsumme

Die Dateien in diesem Repository und im Release sind byte-gleich. SHA-256 (auch in `SHA256SUMS.txt`):

```
9a292418961f40b27331d84cf7f53718701089c53eaa5a722b7bb9b92aa83206  Nigin_Haus_v1_16_9.html
b20c8fab1645fcfa12dbbc453b67431d1ac687c47f03661e6177a658af08c6c7  Nigin_Aare_v1_16_9.html
```

Was sich je Version geändert hat, steht in [CHANGELOG.md](CHANGELOG.md).

## Lizenz

Kostenlos spielen und unverändert nicht-kommerziell weitergeben ist erlaubt, mit Herkunftsangabe. Alles Weitere regelt die [NIGIN Spielnutzungs-Lizenz](LICENSE.md).

## Die NIGIN-Welten

Nigin ist ein Füchslein, das mit Tierwesen durch verschiedene Welten zieht. Jede Welt ist eine eigene, offline spielbare Datei:

- [Drei Wesen](https://github.com/marcohost33-maker/nigin-drei-wesen), Fuchs, Rabe und Geist in einer kleinen 3D-Welt · [▶ spielen](https://marcohost33-maker.github.io/nigin-drei-wesen/)
- **Hauswelt**, Atelierhaus und Aarewelt zum Erkunden in 3D *(du bist hier)*
- [Wasserwelt](https://github.com/marcohost33-maker/nigin-wasserwelt), interaktive 3D-Wasserwelt mit Wetter und Unterwasser · [▶ spielen](https://marcohost33-maker.github.io/nigin-wasserwelt/)
- [Weltengenerator](https://github.com/marcohost33-maker/nigin-weltengenerator-studio), Landschaften aus Parametern und Hex-Baukasten · [▶ spielen](https://marcohost33-maker.github.io/nigin-weltengenerator-studio/)
- [Städtegenerator](https://github.com/marcohost33-maker/nigin-staedtegenerator), Stadtgenerator mit Comic-Studio und Missionen · [▶ spielen](https://marcohost33-maker.github.io/nigin-staedtegenerator/)
- [Vegetation Lab](https://github.com/marcohost33-maker/nigin-vegetation-lab), Wiese und Kornfeld auf Hexfeldern, mit Wind · [▶ spielen](https://marcohost33-maker.github.io/nigin-vegetation-lab/)

<sub>Coworker Research / Coworkerz · gebaut als Mensch-plus-KI-Zusammenarbeit</sub>
