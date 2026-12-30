# Änderungen – Hivora Sense 3D-Dateien

[English](CHANGELOG.md) · **Deutsch**

Änderungen an der mechanischen Konstruktion, neueste zuerst. In diesem Repository sind nur die
Druckdateien der aktuellen Version veröffentlicht. Das Format folgt grob
[Keep a Changelog](https://keepachangelog.com/de/).

## [V120] – Rastung, liegend gedruckt (aktuell) – 2026-10-27 … 2026-12-30

### 2026-12-30
- Je Kameramodul (OV2640, OV3660, OV5640) eine Druckplatte statt getrennter REV-A/B-Platten. Jede
  Platte enthält den kompletten Satz mit dem passenden Ständer und Fokuswerkzeug.
- Alle Ständer liegen parallel zu den Plattenkanten, der REV-A-Ständer liegt nicht mehr um 45° gedreht.
- Die Platten verwenden das Dach mit Hivora-Logo.
- Druckdateien von V120 in diesem Repository veröffentlicht.
- Stützen (Tree, nur auf dem Druckbett) auf den Platten für die Kameragehäusehälften und den Ständer
  eingeschaltet. Diese Teile brauchen sie.

### 2026-12-29
- Fokuswerkzeug für das OV2640-Objektiv (REV A).
- Dach mit erhabenem Hivora-Logo oben auf der Kuppel (`01b_dach_logo_V120.stl`).
- Versionierte Dateinamen nach dem Schema `NN_name_VNNN`: Teilenummer, Teilename, Konstruktionsversion.
- Es gibt nur noch ein Kameragehäuse: das mit Kühlkörperöffnung und engem Antennenclip.

### 2026-12-20
- Fokuswerkzeug für das OV5640-Objektiv und ein verlängerter Fokusgriff für das OV3660-Objektiv.

### 2026-12-18 / 19
- Senkung mit 45°-Fase um die Objektivbohrung, damit das Fokuswerkzeug das Objektiv bei eingebauter
  Kamera erreicht.

### 2026-12-11
- Ständer REV A für die OV2640-Kamera, 20,5 mm höher als der normale Ständer für die Kameras OV3660 und OV5640.
- Druckplatten für den Bambu Lab A1 mini.
- Engerer Antennenclip, damit die dünne Antenne an der Vorderwand anliegt.

### 2026-11-13
- Größere Deckelöffnung (10,6 × 10,4 mm) für einen 10 × 10 mm Kühlkörper auf dem XIAO-Board.

### 2026-11-12
- Die Kamerakammer passt für das originale XIAO-Kameramodul und das OV5640-Modul mit 120°.

### 2026-10-27 – erste V120
- Die Kameragehäusehälften werden liegend auf der Außenseite gedruckt.
- Schwalbenschwanz mit 45°-Flanken und einer festen Rastnase hält das Gehäuse im Ständer.
- Ständerarm mit Verrundung und zwei Rippen.
- Eine Federzunge oben in der linken Gehäusehälfte verbindet die beiden Hälften.
- Antennenclip an der Vorderseite der rechten Hälfte, LED-Fenster von innen ausgedünnt.
- Die Objektivachse liegt genau auf der Topfachse.

## [V100] – Kamerabox mit Schiebedeckel – 2026-10-27

- Einteilige Kamerabox mit Schiebedeckel statt zwei Gehäusehälften. Nicht weiterverfolgt.

## [V090] – Rastung – 2026-10-26

- Kameraclip entfällt: Das Gehäuse wird in eine Schwalbenschwanznut am Ständer geschoben.
- Dünnere Seitenwände und Lichtschlitze, damit die LEDs sichtbar sind.

## [V080] – Parametrischer Neuaufbau – 2026-10-23

- Kompletter parametrischer Neuaufbau der früheren Konstruktion (v7). Standfuß, Deckelring,
  Becherdeckel und Docht nutzen alle späteren Versionen gemeinsam.

## Vor V080 – ursprüngliche Locktopf-Designs – 2026-05 … 2026-10

- Erste Prototypen: rundes Dach, Kameragehäusehälften mit Clip, Ständer REV A und REV B, Deckelringe und Standfuß.
