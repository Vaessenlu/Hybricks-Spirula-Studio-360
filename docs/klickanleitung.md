# Vom 360°-Video zum 3D-Raum

Lade [Spirula Studio v2026.10.30](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.10.30) für deinen Rechner herunter und öffne das Programm. Für den ersten Versuch reicht ein kurzer Rundgang durch einen leeren Raum. Filme mit der [DJI Osmo 360](https://www.dji.com/360) im Panoramamodus und kopiere die originale `.OSV`-Datei auf deinen Rechner.

Die markierten Ausschnitte stammen aus der deutschen macOS-Ansicht von Spirula Studio v2026.10.16. Unter Windows und in anderen Versionen kann die Anordnung leicht abweichen.

## 1. Neues Projekt öffnen

Klicke auf **Datensatz aus Fotos oder Video erstellen** **(1)**.

![Startseite. Markierung 1 zeigt die Schaltfläche für einen neuen Datensatz.](bilder/01-spirula-start.jpg)

## 2. Video auswählen

- **(2)** Klicke auf **Video hinzufügen** und wähle deine `.OSV`-Datei.
- **(3)** Wähle einen neuen Ausgabeordner. Die Schaltfläche **Durchsuchen …** steht rechts neben dem Feld.
- **(4)** Wähle unter **Voreinstellung** die **360-Kamera** (`360-camera`). Lass **Eingebaut (GPU)** ausgewählt.

![Datensatzfenster. Markierung 2 zeigt Video hinzufügen, 3 das Ordnerfeld und 4 die Voreinstellung.](bilder/02-video-import.jpg)

## 3. Personen ausblenden und Datensatz erstellen

**(5)** Aktiviere bei sichtbaren Personen **Bewegte oder unerwünschte Objekte entfernen**. Wähle **SAM 2.1 Base+** und **Grounding DINO Base**. Fehlende Dateien bekommst du über **Modell holen**.

Wähle **Entfernen, was ich nenne**, gib bei **Was weg soll** `person` ein und klicke auf **Maske ausprobieren**. Prüfe, ob die Person markiert ist. Wenn eine Lehrpuppe mit markiert wird, teste bei **… aber behalten** den Begriff `mannequin` und prüfe die Vorschau erneut.

**(6)** Klicke auf **Datensatz erstellen**. Wähle danach **Im Trainer öffnen**, falls sich der Trainer nicht automatisch öffnet.

![Markierung 5 zeigt den Schalter für die Personenmaskierung. Markierung 6 zeigt Datensatz erstellen.](bilder/03-maskieren-und-erstellen.jpg)

## 4. 3D-Modell berechnen

**(7)** Wähle auch im Trainer **360-Kamera**. **(8)** Prüfe **30.000 Trainingsschritte** und **1.000.000 maximale Splats**. Bei Personenmasken wähle im Maskenmodus **Störendes ignorieren**. **(9)** Klicke auf **Training starten**.

![Trainer. Markierung 7 zeigt das Auswahlmenü, 8 die Trainingswerte und 9 den Startknopf.](bilder/04-training.jpg)

## 5. Ergebnis ansehen

**(10)** Wähle auf der Startseite **Modell oder Rekonstruktion öffnen**. Öffne `splat.ply` aus dem letzten Speicherstand im Trainingsordner. Sieh dir die Szene aus mehreren Blickwinkeln an und prüfe, ob Personen verschwunden sind und wichtige Gegenstände noch sichtbar sind.

![Markierung 10 zeigt die Schaltfläche, mit der sich das fertige Modell öffnen lässt.](bilder/05-modell-oeffnen.jpg)

Für die genauen Hybricks-Einstellungen und die automatische Nachbearbeitung der Masken gibt es den [Prompt für ChatGPT oder Codex Work](../README.md#prompt-f%C3%BCr-chatgpt-oder-codex-work).
