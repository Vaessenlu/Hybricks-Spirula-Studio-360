# Hybricks · Laborräume mit DJI Osmo 360 und Spirula Studio

Diese Anleitung führt von der Aufnahme eines Hochschullabors bis zum bereinigten **3D Gaussian Splat**. Der Splat bildet den sichtbaren Raum ab. Geräte, Puppen und Avatare, die Studierende später bedienen oder bewegen sollen, werden als eigenständige 3D-Assets in der Lehranwendung platziert.

Die Anleitung verwendet Spirula Studio `v2026.11.27` mit englischen Menübezeichnungen. Die Hybricks-Arbeit an 360°-Eingaben und Spirula Studio ist der Ausgangspunkt. Die damalige Firmware, Aufnahmeparameter, Modellgewichte und Trainingskonfiguration konnten nicht rekonstruiert werden. Die Vorgaben unten sind Startwerte für einen neuen, dokumentierten Durchlauf. [Spirula-Release](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.11.27)

## 1. Raum und Kamera vorbereiten

1. Entscheiden, welches Inventar Teil des Raums wird. Für einen Laborraum etwa Tisch, Wände und feste Einbauten stehen lassen. Eine Simulationspuppe oder ein Gerät, das später interaktiv sein soll, vor der Raumaufnahme herausnehmen. Die frei gewordene Tisch- oder Bodenfläche mit aufnehmen.
2. Raum möglichst leer aufnehmen. Monitore mit personenbezogenen Angaben ausschalten oder neutral bespielen. Tafeln, Unterlagen, Namensschilder und Spiegelungen kontrollieren. Licht möglichst gleichmäßig halten und Einstellungen während eines Clips beibehalten.
3. Beide Objektive reinigen, Kamera gerade auf einen schlanken Stab setzen und **Panoramavideo** wählen. Als Startprofil **8K bei 25 oder 30 fps** und das normale Farbprofil nutzen. Bei längeren Aufnahmen oder knappen Ressourcen einen kurzen 6K-Test vergleichen. DJI nennt **0,75 m** als Mindestabstand für optimales Stitching. [DJI-Datenblatt](https://www.dji.com/360/specs) · [DJI-FAQ](https://www.dji.com/360/faq)
4. Einen kurzen Testclip aufnehmen. Prüfen, ob Beschriftungen lesbar sind, ob die Beleuchtung flackert und ob Boden und Wände bei Bewegung scharf bleiben. Bei Unschärfe langsamer gehen, Licht verbessern und die Belichtung bei Bedarf im PRO-Modus anpassen. Eine neue Kamera wird gemäß DJI über **DJI Mimo** aktiviert. Die weitere Splat-Verarbeitung läuft lokal mit Spirula Studio. [DJI-FAQ](https://www.dji.com/360/faq)

## 2. Den Raum ablaufen und die Originale sichern

1. Mit einer zentralen Runde beginnen und dann den Raum entlang der Außenbereiche erfassen. Ruhig gehen, enge Kurven langsam nehmen und die Kamera beim Filmen tatsächlich im Raum versetzen. Die Positionsänderung liefert die Parallaxe, aus der sich räumliche Tiefe ableiten lässt.
2. Von mehreren Höhen um Labortische und Geräteaufbauten gehen. Überlappungen zwischen den Wegen lassen. Bereiche hinter Stühlen, unter Tischkanten, am Fußboden und hinter dem Kamerastab gezielt aus einer zweiten Perspektive erfassen. Eine Runde am Ausgangspunkt schließen, damit wiedererkennbare Raumteile am Anfang und Ende sichtbar sind.
3. Bereiche, die im ersten Durchlauf von einer Person oder einem beweglichen Modell verdeckt sind, in einem **freien Zusatzdurchgang** aufnehmen. Diesen mit dem ersten Durchgang räumlich überlappen lassen und die übrige Einrichtung beibehalten. Glänzende Flächen zusätzlich aus Blickwinkeln aufnehmen, in denen störende Reflexionen schwächer sind.
4. Die originalen **`.OSV`-Dateien** per USB-Dateiübertragung oder microSD auf den Arbeitsrechner kopieren. Die `.LRF`-Begleitdatei ist eine Vorschau mit geringerer Auflösung. Pro Raum zusammengehörige Clips beschriften und außerhalb dieses Repositorys ablegen. [DJI-FAQ zum Transfer](https://www.dji.com/360/faq)

> Der Hauptweg verwendet die Originaldatei mit beiden Fisheye-Ansichten. Wenn ein kompatibler Alternativimport nötig ist, kann ein vollständiges equirektangulares **2:1-Panorama** als 360°-Video dienen. Bei einem Export aus DJI Studio den Panoramamodus wählen und die volle Rundumsicht prüfen. Ein frei gewählter flacher Blickausschnitt enthält nur einen Teil des Raums. DJI Studio ist optionale Herstellersoftware. [Spirula-Datensatzdokumentation](https://github.com/harry7557558/spirula-studio/blob/master/docs/datasets.md#a-dual-fisheye-stitched-by-its-own-calibration) · [DJI-Downloads](https://www.dji.com/360/downloads)

## 3. Datensatz in Spirula Studio anlegen

1. Das passende [Release](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.11.27) für Windows, Linux oder Apple Silicon laden und die Vulkan-Version für die integrierte Verarbeitung verwenden. Auf einem kurzen Clip beginnen. Der Trainingsrechner verarbeitet die Aufnahmen. Studierende öffnen anschließend das fertige Modell in der Lehranwendung oder im Viewer.
2. **Create Dataset from Photos or Video…** wählen, die `.OSV`-Originale desselben Raums hinzufügen und das Datensatzpreset **360 camera** wählen. Einen neuen Ausgabeordner pro Raum angeben. Für den direkten `.OSV`-Import die automatische Verarbeitung der beiden Fisheye-Spuren verwenden und in der Eingabevorschau prüfen. Bei einem gestitchten Vollpanorama die equirektangulare 360°-Projektion prüfen. [Spirula-GUI-Quellcode](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/i18n/catalog/Dataset.h) · [Native 360°-Formate](https://github.com/harry7557558/spirula-studio/blob/master/docs/datasets.md#a-dual-fisheye-stitched-by-its-own-calibration)
3. Zuerst die Frame-Auswahl des Presets prüfen. Bei dichter Bewegung zusätzliche scharfe Frames auswählen lassen. Bei vielen beinahe identischen Frames die Abtastrate senken oder den stillstehenden Abschnitt kürzen. Die Video-Bildrate der DJI und die Zahl der für den Datensatz ausgewählten Bilder im [Durchlaufprotokoll](docs/durchlaufprotokoll.md) getrennt erfassen.
4. Vor **Create Dataset** die Maskierung einstellen. Spirula extrahiert die Bilder und rekonstruiert Kamerapositionen und eine erste Punktwolke mit dem eingebauten SfM. Die Szenenvorschau prüfen. Die Kameras sollen dem zurückgelegten Weg folgen. Mehrere versetzte Raumkopien oder fehlende Raumabschnitte zuerst durch Korrektur der Eingabe, der Masken oder durch zusätzliche Aufnahmen beheben. [Spirula-GUI und Datensatzablauf](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/app/README.md)

## 4. Personen und unerwünschte Objekte maskieren

### KI-Modell und Prompts

Im Datensatzfenster **Remove moving or unwanted objects** aktivieren und **Remove what I name** wählen. **SAM 2.1 Base+ mit Grounding DINO** verwenden. Grounding DINO findet die per Text beschriebenen Objekte im Bild. SAM 2.1 grenzt die zugehörigen Bildpixel ab. Wenn Gewichte fehlen, zeigt **Get the model** die Downloads und zugehörigen Lizenzbedingungen an. Spirula Studio steht unter GPL-3.0, SAM 2.1 unter Apache-2.0. Das optionale SAM 3 hat eigene Lizenzbedingungen. [Modellwechsel in v2026.9.30](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.9.30) · [Lizenzangaben von Spirula](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/README.md#notes-regarding-third-party-licensing)

In **What to remove** kurze englische Begriffe eingeben. Die Felder trennen Begriffe mit Semikolon. Die folgenden Beispiele einzeln in **Try the mask…** prüfen und an den Raum anpassen. [360°-Preset im Quellcode](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/app/gui/DatasetPreset.cpp) · [Spirula-GUI-Texte](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/i18n/catalog/Dataset.h)

| Was soll verschwinden? | Beispiel für **What to remove** | Was ist zu prüfen? |
| --- | --- | --- |
| Personen, Kamerabediener und Ausrüstung | `person; photographer; hand; backpack; selfie stick; shadow of person` | Hände am Stab, Schuhe am Boden und Spiegelbilder auf beiden Objektiven prüfen. Bei Bedarf `tripod` ergänzen. |
| Temporär mitgefilmte Simulationspuppe | `training mannequin; medical mannequin` | Prüfen, ob der Tisch sowie der Hintergrund in anderen Frames unverdeckt sichtbar sind. |
| Ein Gegenstand, der beim Scan noch im Labor stand | Zum Beispiel `rolling stool` | Bei ähnlichen Stühlen die jeweilige Maske manuell korrigieren. |

Wenn eine Puppe, Statue oder ein Poster im Raum bleiben soll, passende Begriffe in **…but keep** testen. Bei sehr ähnlichen Gegenständen die Masken gezielt nachbearbeiten. Eine Formmaske eignet sich für einen Stab oder einen Bildbereich, der bei derselben Kameramontage dauerhaft stört. Sie bleibt im Bildkoordinatensystem und muss pro betroffener Ansicht kontrolliert werden. [Maskenerstellung und Korrekturmöglichkeiten](https://github.com/harry7557558/spirula-studio/issues/179)

### Masken kontrollieren und mit ihnen trainieren

1. Über **Try the mask…** Frames vom Anfang, aus der Mitte und vom Ende prüfen. Zusätzlich in Ecken, Spiegeln und auf beiden Objektiven nachsehen. Fehlende Teile ergänzen. Zu weit reichende Masken korrigieren, damit Boden, Labortisch und Türrahmen genügend sichtbare Merkmale für die Kamerarekonstruktion behalten.
2. **Create Dataset** starten. Im erstellten Datensatz **Correct Masks** öffnen. **Add** erweitert den ausgeschlossenen Bereich, **Subtract** holt übermaskierte Fläche zurück. Änderungen speichern. Wenn die korrigierten Masken die Merkmalsuche und Kamerapositionen beeinflussen sollen, **Reconstruct again** mit den aktualisierten Masken ausführen und die manuellen Korrekturen erhalten. [Maskeneditor](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/i18n/catalog/MaskEdit.h) · [Datensatzdokumentation zu Masken](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/docs/datasets.md#masks)
3. **Open in Trainer** wählen. **Mask mode → Ignore distractors** für vorübergehende Störer setzen. Damit lässt das Training ihre Bildpunkte aus und lernt die sichtbare Raumfläche aus anderen Ansichten. **Cut out background** ist für einen Freisteller vorgesehen. Es behandelt ausgeschnittene Bildbereiche als leeren Raum. **Segment & ignore** kombiniert beide Verhaltensweisen für Masken mit drei Klassen. [Bedeutung der Trainingsmasken](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/docs/datasets.md#masks)

Wenn eine Stelle in allen Frames verdeckt bleibt, fehlt die Information über die Fläche dahinter. Dann den Raumabschnitt frei aufnehmen und den Datensatz mit den zusätzlichen Ansichten neu aufbauen. Das gilt auch beim Entfernen einer Puppe vom Labortisch oder einer Person vor einer Tür.

## 5. Trainieren und den fertigen Splat bereinigen

1. Im Trainer zunächst das 360°-Trainingspreset beziehungsweise die für den Datensatz vorgeschlagenen Einstellungen verwenden. Den Ausgabeordner, Trainingsschritte, Bildauflösung, Splat-Limit und die SH-Stufe (blickwinkelabhängige Farbe) notieren. **Start Training** wählen und den Lauf im Viewer kontrollieren. Bei Speichermangel zunächst die Trainingsauflösung oder das Splat-Limit reduzieren und den Vergleich als eigenen Lauf sichern. Für die Wiederholung **Save as preset…** bei Datensatz und Training nutzen und die `config.json` aus dem Trainingslauf ablegen. [Spirula-GUI und Training](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/app/README.md)
2. Die `splat.ply` aus dem Trainingslauf als Arbeitsstand sichern. **Edit the model** wählen oder die Datei im Viewer öffnen und **Edit** wählen. Mit **Brush select**, **Lasso select**, **Polygon select** oder **Box select** kleine Gruppen unerwünschter Gaussians markieren. Die Auswahl vor **Delete** aus einer zweiten Richtung prüfen. Bei Resten vor einer Wand **Visible only** oder **Limit by distance** nutzen, um die Auswahl auf sichtbare Splats oder einen Tiefenbereich zu begrenzen. Direkt an Boden oder Arbeitsplatte vorsichtig in kleinen Bereichen arbeiten. Über **Save a copy…** eine neue **Gaussian splat PLY** speichern. [Bearbeitungsfunktionen im Spirula-Release](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/src/i18n/catalog/Edit.h)
3. Wenn noch eine weitgehend vollständige Person oder ein großes bewegliches Objekt in der Szene steckt, zur Maskierung oder Aufnahme zurückgehen. Das Löschen vorhandener Splats legt nur bereits erfasste Flächen frei. Für kleine Reste lässt sich die Y-up-PLY bei Bedarf auch im quelloffenen **SuperSplat** bearbeiten. Dort vor einer 2D-Auswahl neben einer Wand **X-Ray** ausschalten. In diesem Modus wird die sichtbare Oberfläche ausgewählt. [Spirula-Release mit Y-up-Export](https://github.com/harry7557558/spirula-studio/releases/tag/v2026.11.27) · [SuperSplat-Auswahlwerkzeuge](https://developer.playcanvas.com/user-manual/supersplat/editor/editing-splats/)

### Physisches Objekt, Splat und separates 3D-Modell

| Was ist im Ergebnis zu sehen? | Wo wird es entfernt oder ersetzt? |
| --- | --- |
| Eine Puppe oder ein Wagen stand tatsächlich im Labor | Vor der Aufnahme herausnehmen oder in den betroffenen Bildern maskieren. Die sichtbar gewordene Umgebung aus mehreren Positionen aufnehmen. |
| Nach dem Training schweben noch Reste im Raum | Den betroffenen Bereich im Splat-Editor markieren und aus einer Arbeitskopie löschen. Die bereinigte Datei neu exportieren. |
| Ein Avatar oder Gerät wurde später als eigenes 3D-Asset in der Lehranwendung eingebaut | Das Objekt in der Szene der Lehranwendung ausblenden, löschen oder austauschen. Der separat geladene Raum-Splat kann weiterverwendet werden. |

## 6. Export und Abnahme für den Lehrbetrieb

1. Die **bereinigte Splat-PLY** in voller Qualität als Master sichern. Für die Weiterverarbeitung direkt in SuperSplat **Export Y-up PLY** im Spirula-Training aktivieren und diese Trainingsdatei dort bereinigen. Eine mit **Save a copy…** im Spirula-Editor gespeicherte Kopie verwendet die nativen Achsen von Spirula. Wer diese Kopie in SuperSplat lädt, richtet sie dort bei Bedarf neu aus. Für eine kleinere Webfassung beispielsweise SOG oder SPZ erst wählen, wenn der konkrete Zielviewer das Format und die Version unterstützt. Eine Splat-PLY enthält Gaussians für die Darstellung. Für greifbare Geräte, Kollisionen oder gesperrte Bereiche braucht die Lehranwendung eigene 3D-Geometrie. [Spirula-Dokumentation zu PLY und Achsen](https://github.com/harry7557558/spirula-studio/blob/v2026.11.27/docs/ply-exports.md) · [SuperSplat-Exportformate](https://developer.playcanvas.com/user-manual/supersplat/editor/import-export/)
2. Die auszugebende Datei frisch im Zielviewer oder in der Anwendung laden. Orientierung und Maßstab anhand eines gemessenen Abstands prüfen, etwa Tischlänge oder Türbreite. Den Raum aus typischen Sichtpositionen und im Nahbereich begehen. Auf Löcher, schwebende Reste, fehlende Arbeitsflächen und verbleibende Personen, Spiegelbilder, Bildschirme oder Namensschilder schauen.
3. Die Laptop-Version auf einem repräsentativen Studierendenrechner testen. Dateigröße, Ladezeit und flüssige Bewegung beurteilen. Bei Bedarf eine kleinere Fassung exportieren und die Abnahme darauf wiederholen.
4. Nur freigegebene Ergebnisse teilen. Originalvideos können Ton, Personen und Metadaten enthalten. Auch extrahierte Bilder, Masken und Checkpoints können auf Originalaufnahmen zurückführen. Diese Dateien projektintern ablegen. Das [Durchlaufprotokoll](docs/durchlaufprotokoll.md) mit den verwendeten Einstellungen zur Ergebnisdatei legen.

## Wenn etwas schiefläuft

| Symptom | Nächster Schritt |
| --- | --- |
| `.OSV` bricht bei der Frame-Auswahl ab | Einen kurzen Clip direkt von der Kamera in der Referenzversion prüfen. Ein bekannter Fehler in `v2026.10.16` behandelte den eingebetteten Vorschaustream als dritte Kamera und wurde in einem späteren Build korrigiert. [Spirula-Issue #265](https://github.com/harry7557558/spirula-studio/issues/265) · [Korrektur #267](https://github.com/harry7557558/spirula-studio/pull/267) |
| Zwei versetzte Raumteile oder viele unregistrierte Bilder | Ausreichend überlappende Wege und scharfe Frames prüfen. Auf temporär maskierte Merkmale achten. Schwach erfasste Bereiche mit Verbindung zu bereits gut erkannten Flächen nachfilmen. |
| Die KI erfasst eine Person nur teilweise | Engere Begriffe ergänzen, Maskenvorschau auf beiden Linsen prüfen und problematische Stellen manuell korrigieren. Spiegelungen gesondert betrachten. |
| Ein gewollter Dummy oder ein Poster verschwindet | Schutzbegriffe im Feld **…but keep** testen und die Masken an den betroffenen Frames korrigieren. |
| Nach dem Löschen ist ein Loch im Boden oder Tisch | Zum letzten intakten Stand zurückgehen. Beim Entfernen der Reste die Auswahl verkleinern. Wenn saubere Sicht auf die Fläche fehlt, Zusatzansichten aufnehmen und neu trainieren. |
