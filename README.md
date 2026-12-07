# Hybricks · 360°-Laborscan mit Spirula Studio

So haben wir im Hybricks-Labor am 24. November 2026 aus einer 360°-Aufnahme einen begehbaren Gaussian Splat erstellt.

**Zum Einstieg** · [Aufnahmeanleitung](#mit-der-dji-osmo-360-filmen) · [Bebilderte Klickanleitung](docs/klickanleitung.md)

- **Kamera** · [DJI Osmo 360](https://www.dji.com/360). Das originale `.OSV` enthielt zwei synchronisierte Fischaugen-Spuren mit je 3840 × 3840 Pixeln, 25 fps und 10-Bit-HEVC. Der Weißabgleich blieb fest.
- **Software** · [Spirula Studio v2026.10.30](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.10.30), der in unserem Lauf verwendete Open-Source-Release. Wir nutzten die CLI mit Vulkan unter Windows. Für die Masken-Skripte kam Python 3.12 mit `numpy`, `Pillow`, `opencv-python` und `pycolmap` hinzu.

## Mit der DJI Osmo 360 filmen

So filmst du einen Raum, damit Spirula Studio daraus ein begehbares 3D-Modell berechnen kann. Der Laufweg führt die Kamera an mehreren Positionen an denselben Flächen vorbei. Aus diesen Blickwinkeln kann die Software Tiefe und Abstände im Raum bestimmen.

### Kamera einstellen

- Reinige beide Linsen. Schalte im Raum gleichmäßiges Licht ein und lass Möbel und Geräte während der Aufnahme an ihrem Platz.
- Tippe unten links auf das Modussymbol und wähle **360° → Panoramavideo**. Wische in der Vorschau vom unteren Rand nach oben und stelle **8K bei 25 Bildern pro Sekunde** ein.
- Aktiviere rechts in den Bildeinstellungen **PRO** und stelle einen festen Weißabgleich passend zum Raumlicht ein. So bleiben die Farben beim Rundgang gleich. [DJI-Handbuch mit Menübildern](https://dl.djicdn.com/downloads/Osmo_360/20250724/Osmo_360_User_Manual_v1.0_de.pdf#page=15)

### Den Raum ablaufen

Halte die Kamera auf einem geraden Stab etwas vor dir, etwa auf Brust- bis Augenhöhe. Geh langsam mit kleinen, gleichmäßigen Schritten. Lass zu Wänden und Geräten nach Möglichkeit etwa einen Meter Abstand.

1. **Runde am Rand.** Starte am Eingang und filme einmal entlang der begehbaren Raumseiten.
2. **Versetzt durch den Raum.** Geh auf einer zweiten Bahn an Tischen und Geräten vorbei. Nimm wichtige Ecken und verdeckte Seiten bei Bedarf aus einer anderen Höhe auf. Beende die Aufnahme in einem Bereich, den du schon gefilmt hast.

![Beispiel für einen Laufweg im Labor. Die blaue Runde führt vom Eingang am Rand entlang. Die orangefarbene Bahn führt versetzt um den Labortisch.](docs/bilder/00-aufnahmeroute.png)

### Aufnahme prüfen und kopieren

Spiele die Aufnahme kurz auf der Kamera ab. Achte auf scharfe Bilder und darauf, dass wichtige Ecken und Geräte sichtbar sind. Verbinde die eingeschaltete Kamera per USB-Datenkabel und wähle **Dateiübertragung: USB**. Kopiere die originale `.OSV` aus **DCIM → DJI 001** in einen Ordner auf deinem Rechner. [DJI-Anleitung zur Dateiübertragung](https://support.dji.com/help/content?customId=de-de03400006849&documentType=artical&lang=de&paperDocType=paper&re=DE&spaceId=34)

## Einstellungen und Modelle

| Schritt | So lief es im Hybricks-Labor |
| --- | --- |
| Einzelbilder | Beide Objektive synchron direkt aus der `.OSV` auslesen. Bewegungsabhängig rund 2,5 scharfe Bildpaare pro Sekunde auswählen. Der Clip ergab 973 Paare. |
| Personenmasken | **SAM 2.1 Hiera Base+ (F16 GGML)** und **Grounding DINO Base** verfolgen den Begriff `person` auf beiden Spuren. Die Masken um 2 % erweitern und den gültigen Bildkreis jedes Objektivs begrenzen. |
| Kamerapositionen | Spirulas SfM mit Qualität `high`, Dual-Fisheye-Rig, `opencv-fisheye` und Kameratelemetrie aus der `.OSV`. Personenmasken gelten zuerst für die Kamerarekonstruktion. |
| Puppe und Skelett | Nach der Kamerarekonstruktion stellte ein eigenes Skript stationäre, fälschlich als Person markierte Bereiche wieder frei. Kameraführende Person, Hand und Stab blieben maskiert. |
| Punktwolke und Training | **RoMa v2.0.1** erzeugte mit Preset `balanced` die dichte Startpunktwolke. Training mit `360-camera` / `medium`, 30.000 Schritten, SH 3, maximal 1 Mio. Splats und den beiden Robustheitsoptionen auf `mild`. Ausgabe als `splat.ply`. |

Die Werte stammen aus dem ursprünglichen Laufskript, dem Laufprotokoll und der gespeicherten Trainingskonfiguration. Für die verwendeten RoMa-Gewichte gelten zusätzlich die DINOv3-Bedingungen. [Hinweise zu RoMa](https://github.com/harry7557558/spirula-studio/blob/v2026.10.30/docs/dense.md) · [Durchlaufprotokoll für eigene Scans](docs/durchlaufprotokoll.md)

## Prompt für ChatGPT oder Codex Work

Diesen Block kopieren und die beiden Ordner einsetzen.

```text
Richte den Hybricks-Workflow für einen Gaussian Splat aus DJI-Osmo-360-Video lokal ein.

Eingabeordner mit originalen .OSV-Dateien: [EINGABEORDNER]
Neuer Arbeits- und Ausgabeordner: [AUSGABEORDNER]
Kamera: https://www.dji.com/360
Spirula Studio: https://github.com/harry7557558/spirula-studio/releases/tag/v2026.10.30

1. Prüfe Betriebssystem, Architektur, GPU/Vulkan und vorhandene Installationen.
   Richte den passenden Vulkan-Build von v2026.10.30 aus dem offiziellen Release ein.
   Nutze den eingebauten Videodecoder für den ersten .OSV-Test. Installiere Python 3.12
   für die Masken-Nachbearbeitung in einer eigenen Umgebung und dort numpy, Pillow,
   opencv-python und pycolmap. Prüfe die CLI-Optionen gegen --help dieser Version.

2. Nutze die im Spirula-Release angegebenen Modelldateien. Verwende den Modelldownload
   in Spirula oder speichere die folgenden Dateien im selben lokalen Modellordner.
   - SAM 2.1 Base+: https://huggingface.co/PABannier/sam3.cpp/resolve/main/sam2.1_hiera_base_plus_f16.ggml
   - Grounding DINO Base: https://huggingface.co/IDEA-Research/grounding-dino-base/resolve/main/model.safetensors
     Lokal als grounding-dino-base.safetensors speichern.
   - DINO-Vokabular: https://huggingface.co/IDEA-Research/grounding-dino-tiny/resolve/main/vocab.txt
     Lokal als bert-base-uncased-vocab.txt speichern.
   - RoMa v2: https://github.com/Parskatt/RoMaV2/releases/download/v2.0.1/romav2.0.1.pt
   Prüfe die Lizenzbedingungen der Modelle inklusive DINOv3 für den RoMa-Checkpoint.

3. Extrahiere beide Fischaugen als cam0 und cam1 mit spirula sam extract. Die
   Hybricks-Optionen waren --sync --360 off --skip 10 --keep -1 --adaptive
   --blur-reject 5 --quality 97. Bei 25 fps ergaben sich rund 2,5 Bildpaare pro
   Sekunde. Erhalte die synchronen Paare und untersuche zunächst einen kurzen Clip.

4. Verfolge pro Objektiv person mit spirula sam track, dem SAM-Gewicht als --model,
   dem DINO-Gewicht als --detector und --dilate-ratio 0.02. Ordne jede Maske ihrem
   Originalframe zu und begrenze sie auf den kalibrierten Bildkreis der Linse.
   Schwarz bedeutet auslassen. Sichere diese Masken separat. Rekonstruiere mit
   Spirula SfM in Qualität high, Video-Sequenzen cam0,cam1, Rig dual-fisheye=cam0,cam1,
   opencv-fisheye, .OSV-Telemetrie und Verfeinerung des Hauptpunkts. Verwende zur
   Auflösung und Kamera passende Kalibrierwerte.

5. Erzeuge erst danach die Trainingsmasken. Nutze die Kamerapositionen, um aus
   mehreren nahen Blickwinkeln am selben Ort erkannte Objekte zu bestimmen und
   deren überprüfte Bildbereiche freizugeben. Bei Hybricks waren das Puppe und
   Skelett. Nutze bei Bedarf eine lokal markierte Region oder manuelle Korrekturen.
   Die bewegte Person, ihre Hand und der Stab bleiben maskiert. Sichere bei Bedarf
   den unteren Bildrand gegen versehentliche Freigaben ab.
   Prüfe beide Objektive anhand von Beispielbildern, bevor du trainierst.

6. Berechne die dichte Startpunktwolke mit spirula dense, --preset balanced und
   dem RoMa-v2-Checkpoint. Trainiere mit spirula train 360-camera --quality medium
   --distraction-robustness mild --floater-suppression mild. Kontrolliere 30.000
   Schritte, SH 3, ein Limit von 1.000.000 Splats und aktive Masken mit ignorierten
   Bildbereichen (load_masks=true, apply_loss_for_mask=false). Verwende die dichte
   Punktwolke als Initialisierung. Öffne splat.ply zur Ergebnisprüfung.

7. Mit Rechnerzugriff richte den Workflow ein, führe den kurzen Test aus und
   dokumentiere die installierten Versionen, Gewichte und Ausgabeorte. Ohne
   Rechnerzugriff gib ausführbare Schritte für das konkrete Betriebssystem aus.
   Arbeite lokal, verwende einen neuen Ausgabeordner und erhalte die Originale.
```
