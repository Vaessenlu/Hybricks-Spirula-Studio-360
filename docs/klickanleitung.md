# Vom 360°-Video zum 3D-Raum

## Mit der DJI Osmo 360 filmen

### Kamera einstellen

- Reinige beide Linsen. Schalte im Raum gleichmäßiges Licht ein und lass Möbel und Geräte während der Aufnahme an ihrem Platz.
- Tippe unten links auf das Modussymbol und wähle **360° → Panoramavideo**. Wische in der Vorschau vom unteren Rand nach oben und stelle **8K bei 25 Bildern pro Sekunde** ein.
- Wähle rechts in den Bildeinstellungen **PRO** und wähle einen festen Weißabgleich passend zum Raumlicht. So bleiben die Farben beim Rundgang gleich. [DJI-Handbuch mit Menübildern](https://dl.djicdn.com/downloads/Osmo_360/20250724/Osmo_360_User_Manual_v1.0_de.pdf#page=15)

### Den Raum ablaufen

Halte die Kamera auf einem geraden Stab etwas vor dir, etwa auf Brust- bis Augenhöhe. Geh langsam mit kleinen, gleichmäßigen Schritten. Lass zu Wänden und Geräten nach Möglichkeit etwa einen Meter Abstand. Wenn du dich durch den Raum bewegst, sieht die Kamera dieselben Flächen aus verschiedenen Blickwinkeln.

1. **Runde am Rand.** Starte am Eingang und filme einmal entlang der begehbaren Raumseiten.
2. **Versetzt durch den Raum.** Geh auf einer zweiten Bahn an Tischen und Geräten vorbei. Nimm wichtige Ecken und verdeckte Seiten bei Bedarf aus einer anderen Höhe auf. Beende die Aufnahme in einem Bereich, den du schon gefilmt hast.

![Beispiel für einen Laufweg im Labor. Die blaue Runde führt vom Eingang am Rand entlang. Die orangefarbene Bahn führt versetzt um den Labortisch.](bilder/00-aufnahmeroute.png)

### Aufnahme prüfen und kopieren

Spiele die Aufnahme kurz auf der Kamera ab. Achte auf scharfe Bilder und darauf, dass wichtige Ecken und Geräte sichtbar sind. Verbinde die eingeschaltete Kamera per USB-Datenkabel und wähle **Dateiübertragung: USB**. Kopiere die originale `.OSV` aus **DCIM → DJI 001** in einen Ordner auf deinem Rechner. [DJI-Anleitung zur Dateiübertragung](https://support.dji.com/help/content?customId=de-de03400006849&documentType=artical&lang=de&paperDocType=paper&re=DE&spaceId=34)

## Das Video in Spirula Studio verarbeiten

Lade [Spirula Studio v2026.10.30](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.10.30) für deinen Rechner herunter und öffne das Programm.

Die markierten Ausschnitte stammen aus der deutschen macOS-Ansicht von Spirula Studio v2026.10.16. Unter Windows und in anderen Versionen kann die Anordnung leicht abweichen.

### 1. Neues Projekt öffnen

Klicke auf **Datensatz aus Fotos oder Video erstellen** **(1)**.

![Startseite. Markierung 1 zeigt die Schaltfläche für einen neuen Datensatz.](bilder/01-spirula-start.jpg)

### 2. Video auswählen

- **(2)** Klicke auf **Video hinzufügen** und wähle deine `.OSV`-Datei.
- **(3)** Wähle einen neuen Ausgabeordner. Die Schaltfläche **Durchsuchen …** steht rechts neben dem Feld.
- **(4)** Wähle unter **Voreinstellung** die **360-Kamera** (`360-camera`). Lass **Eingebaut (GPU)** ausgewählt.

![Datensatzfenster. Markierung 2 zeigt Video hinzufügen, 3 das Ordnerfeld und 4 die Voreinstellung.](bilder/02-video-import.jpg)

### 3. Personen ausblenden und Datensatz erstellen

**(5)** Aktiviere bei sichtbaren Personen **Bewegte oder unerwünschte Objekte entfernen**. Wähle **SAM 2.1 Base+** und **Grounding DINO Base**. Fehlende Dateien bekommst du über **Modell holen**.

Wähle **Entfernen, was ich nenne**, gib bei **Was weg soll** `person` ein und klicke auf **Maske ausprobieren**. Prüfe, ob die Person markiert ist. Wenn eine Lehrpuppe mit markiert wird, teste bei **… aber behalten** den Begriff `mannequin` und prüfe die Vorschau erneut.

**(6)** Klicke auf **Datensatz erstellen**. Wähle danach **Im Trainer öffnen**, falls sich der Trainer nicht automatisch öffnet.

![Markierung 5 zeigt den Schalter für die Personenmaskierung. Markierung 6 zeigt Datensatz erstellen.](bilder/03-maskieren-und-erstellen.jpg)

### 4. 3D-Modell berechnen

**(7)** Wähle auch im Trainer **360-Kamera**. **(8)** Prüfe **30.000 Trainingsschritte** und **1.000.000 maximale Splats**. Bei Personenmasken wähle im Maskenmodus **Störendes ignorieren**. **(9)** Klicke auf **Training starten**.

![Trainer. Markierung 7 zeigt das Auswahlmenü, 8 die Trainingswerte und 9 den Startknopf.](bilder/04-training.jpg)

### 5. Ergebnis ansehen

**(10)** Wähle auf der Startseite **Modell oder Rekonstruktion öffnen**. Öffne `splat.ply` aus dem letzten Speicherstand im Trainingsordner. Sieh dir die Szene aus mehreren Blickwinkeln an und prüfe, ob Personen verschwunden sind und wichtige Gegenstände noch sichtbar sind.

![Markierung 10 zeigt die Schaltfläche, mit der sich das fertige Modell öffnen lässt.](bilder/05-modell-oeffnen.jpg)

Für die genauen Hybricks-Einstellungen und die automatische Nachbearbeitung der Masken gibt es den [Prompt für ChatGPT oder Codex Work](../README.md#prompt-f%C3%BCr-chatgpt-oder-codex-work).
