# Hivora Sense – Druckdateien

[English](README.md) · **Deutsch**

Hivora Sense ist ein KI-Kameraaufsatz, der Asiatische Hornissen (*Vespa velutina*) am Locktopf
erkennt. Dieses Repository enthält die druckfertigen 3D-Dateien der aktuellen Konstruktion (V120).
Die FreeCAD-Quelldateien sind hier nicht veröffentlicht.

## Links

- Dokumentation: <https://docs.hivora.eu>
  - Aufbauanleitung: [Englisch](https://docs.hivora.eu/en/sense/montage.html) · [Deutsch](https://docs.hivora.eu/de/sense/montage.html)
  - Material und Stückliste: [Englisch](https://docs.hivora.eu/en/sense/material.html) · [Deutsch](https://docs.hivora.eu/de/sense/material.html)
  - 3D-Druck: [Englisch](https://docs.hivora.eu/en/sense/3d-druck.html) · [Deutsch](https://docs.hivora.eu/de/sense/3d-druck.html)
  - Kamera scharf stellen: [Englisch](https://docs.hivora.eu/en/sense/kamera-einstellen.html) · [Deutsch](https://docs.hivora.eu/de/sense/kamera-einstellen.html)
  - Software und Firmware: [Englisch](https://docs.hivora.eu/en/sense/software.html) · [Deutsch](https://docs.hivora.eu/de/sense/software.html)
  - Fehlersuche, Kameras unterscheiden: [Englisch](https://docs.hivora.eu/en/sense/fehlersuche.html#kamera-revision) · [Deutsch](https://docs.hivora.eu/de/sense/fehlersuche.html#kamera-revision)
- Website: <https://hivora.eu>
- Community-Forum: <https://hivora.discourse.group/>

## Inhalt

| Pfad | Inhalt |
|---|---|
| `3D_Files/Konstruktion/v12/Druckdateien/` | Druckdateien der Konstruktion V120: je Kameramodul eine Druckplatte (3MF) und jedes Teil als einzelne STL |
| `3D_Files/Konstruktion/v12/Druckdateien/LIESMICH.md` | Welche Datei für welche Kamera, Material und Druckeinstellungen ([English](3D_Files/Konstruktion/v12/Druckdateien/README.md)) |
| `images/` | Bilder der Teile und Druckplatten, Fotos der Kameramodule |
| `CHANGELOG.de.md` | Änderungen an der Konstruktion, nach Version ([English](CHANGELOG.md)) |
| `LICENSE` | GNU General Public License v3 |

## Download

Alle Dateien für eine Kamera als ZIP (Druckplatte und alle Teile als STL), aus dem [aktuellen Release](https://github.com/mariolukas/hivora-sense/releases/latest):

- Rev. A, OV2640: [`Hivora_Sense_Druckdateien_OV2640.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV2640.zip)
- Rev. B, OV3660: [`Hivora_Sense_Druckdateien_OV3660.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV3660.zip)
- Rev. C, OV5640: [`Hivora_Sense_Druckdateien_OV5640.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV5640.zip)
- Alle drei Kameras: [`Hivora_Sense_Druckdateien_alle.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_alle.zip)

## Welche Kamera habe ich?

Seeed hat beim XIAO ESP32-S3 Sense mehrfach das Kameramodul gewechselt. Ständer und Fokuswerkzeug
müssen zur Kamera passen. Welche du hast, erkennst du an der Aufschrift auf dem gelben Flachbandkabel
zwischen Kamera und Platine.

| Rev. A – OV2640 | Rev. B – OV3660 | Rev. C – OV5640 |
|---|---|---|
| <img src="images/kameras/kameramodul-ov2640-rev-a.jpeg" width="180" alt="Kameramodul Rev. A: kleines Objektiv in einem hohen, eckigen Halter, auf dem Flachbandkabel steht MJY20FF-F3"> | <img src="images/kameras/kameramodul-ov3660-rev-b.jpeg" width="180" alt="Kameramodul Rev. B: größeres Objektiv mit breitem Ring, auf dem Flachbandkabel steht OV3660"> | <img src="images/kameras/kameramodul-ov5640-rev-c.jpeg" width="180" alt="Kameramodul Rev. C: Objektiv mit Kerben am Rand, auf dem Flachbandkabel steht OV5640"> |
| Ausgeliefert ab 2023 (Marktstart) bis Mitte 2025 | Ausgeliefert ab Mitte 2025 | Ausgeliefert ab etwa Herbst 2026 |
| Flachbandkabel: **MJY20FF-F3** | Flachbandkabel: **OV3660** | Flachbandkabel: **OV5640** (Fixfokus) |
| Langer Ständer, Fokuswerkzeug OV2640, Platte `…_OV2640_V120.3mf` | Normaler Ständer, Fokusgriff OV3660, Platte `…_OV3660_V120.3mf` | Normaler Ständer, Fokuswerkzeug OV5640, Platte `…_OV5640_V120.3mf` |

Die Zeitangaben sind ungefähr. Seeed hat die OV2640 am 30. Juni 2025 durch die OV3660 ersetzt ([PCN20250630-010](https://files.seeedstudio.com/wiki/SeeedStudio-XIAO-ESP32S3/res/PCN-XIAO_ESP32-S3_Sense_Series_Camera_Upgrade.pdf)). Für den Wechsel zur OV5640 gibt es keine Änderungsmitteilung, er steht seit Oktober 2026 im [Seeed-Wiki](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/). In jeder Übergangszeit und aus älteren Händlerbeständen können Boards noch mit der vorherigen Kamera kommen. Prüf deshalb immer die Aufschrift auf dem Flachbandkabel.

## Druckplatten (Bambu Studio, A1 mini)

Je Kameramodul eine Platte mit allen Teilen für einen Hivora Sense in Drucklage. PETG, 0,16 mm Schichthöhe, etwa 3 h. Die Kameragehäusehälften und der Ständer brauchen Stützen (Tree, nur auf dem Druckbett); auf den Platten sind sie schon eingeschaltet. Die Platte vor dem Druck in Bambu Studio neu slicen.

| Kamera | Druckplatte |
|---|---|
| **Rev. A**<br>OV2640 | <img src="images/druckplatten/druckplatte-ov2640.webp" width="400" alt="Druckplatte OV2640"><br>[`Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf)<br>langer Ständer, Fokuswerkzeug OV2640 |
| **Rev. B**<br>OV3660 | <img src="images/druckplatten/druckplatte-ov3660.webp" width="400" alt="Druckplatte OV3660"><br>[`Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf)<br>normaler Ständer, Fokusgriff OV3660 |
| **Rev. C**<br>OV5640 | <img src="images/druckplatten/druckplatte-ov5640.webp" width="400" alt="Druckplatte OV5640"><br>[`Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf)<br>normaler Ständer, Fokuswerkzeug OV5640 |

## Stückliste

Jedes Teil als einzelne STL, schon in Drucklage. Ein Klick auf den Dateinamen öffnet die Datei auf GitHub, der Download-Knopf ist oben rechts in der Dateiansicht.

| Bild | Teil | Datei | Anzahl |
|---|---|---|---|
| <img src="images/teile/standfuss.webp" width="110" alt="Standfuß"> | Standfuß | [`11_standfuss_V080.stl`](3D_Files/Konstruktion/v12/Druckdateien/11_standfuss_V080.stl) | 1 |
| <img src="images/teile/deckelring.webp" width="110" alt="Deckelring (umgedreht drucken, Ösen auf dem Druckbett)"> | Deckelring (umgedreht drucken, Ösen auf dem Druckbett) | [`10_deckelring_V080.stl`](3D_Files/Konstruktion/v12/Druckdateien/10_deckelring_V080.stl) | 1 |
| <img src="images/teile/staender.webp" width="110" alt="Normaler Ständer für Kamera Rev. B (OV3660) und Rev. C (OV5640)"> | Normaler Ständer für Kamera Rev. B (OV3660) und Rev. C (OV5640)<br><sub>Boards ausgeliefert ab Mitte 2025</sub> | [`03_staender_V120_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/03_staender_V120_Drucklage.stl) | 1 (OV3660, OV5640) |
| <img src="images/teile/staender.webp" width="110" alt="Langer Ständer für Kamera Rev. A (OV2640), 20,5 mm höher"> | Langer Ständer für Kamera Rev. A (OV2640), 20,5 mm höher<br><sub>Boards ausgeliefert ab 2023 (Marktstart) bis Mitte 2025</sub> | [`03_staender_REV_A_V120_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/03_staender_REV_A_V120_Drucklage.stl) | 1 (OV2640) |
| <img src="images/teile/kameragehaeuse_links.webp" width="110" alt="Kameragehäuse, linke Hälfte"> | Kameragehäuse, linke Hälfte | [`02_kameragehaeuse_V120_links_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/02_kameragehaeuse_V120_links_Drucklage.stl) | 1 |
| <img src="images/teile/kameragehaeuse_rechts.webp" width="110" alt="Kameragehäuse, rechte Hälfte (Antennenclip)"> | Kameragehäuse, rechte Hälfte (Antennenclip) | [`02_kameragehaeuse_V120_rechts_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/02_kameragehaeuse_V120_rechts_Drucklage.stl) | 1 |
| <img src="images/teile/dach.webp" width="110" alt="Dach mit Hivora-Logo (5 mm Brim)"> | Dach mit Hivora-Logo (5 mm Brim) | [`01b_dach_logo_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/01b_dach_logo_V120.stl) | 1 |
| <img src="images/teile/fokuswerkzeug_ov2640.webp" width="110" alt="Fokuswerkzeug OV2640: Griffscheibe mit Mulden, Schaft und Hülse mit vier kleinen Zähnen innen in der Tasche und einem Sichtloch in der Mitte"> | Fokuswerkzeug OV2640<br><sub>Rev. A, ausgeliefert ab 2023 (Marktstart) bis Mitte 2025</sub> | [`90_fokuswerkzeug_OV2640_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/90_fokuswerkzeug_OV2640_V120.stl) | 1 (OV2640) |
| <img src="images/teile/fokusgriff_ov3660.webp" width="110" alt="Fokusgriff OV3660"> | Fokusgriff OV3660<br><sub>Rev. B, ausgeliefert ab Mitte 2025</sub> | [`92_fokusgriff_OV3660_lang_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/92_fokusgriff_OV3660_lang_V120.stl) | 1 (OV3660) |
| <img src="images/teile/fokuswerkzeug_ov5640.webp" width="110" alt="Fokuswerkzeug OV5640"> | Fokuswerkzeug OV5640<br><sub>Rev. C, ausgeliefert ab etwa Herbst 2026</sub> | [`91_fokuswerkzeug_OV5640_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/91_fokuswerkzeug_OV5640_V120.stl) | 1 (OV5640) |

Du brauchst **einen** Ständer und **ein** Fokuswerkzeug, passend zu deiner Kamera. Die Kaufteile (Becher, XIAO ESP32-S3 Sense, microSD-Karte, Kabel) stehen unter Material und Stückliste ([Englisch](https://docs.hivora.eu/en/sense/material.html) · [Deutsch](https://docs.hivora.eu/de/sense/material.html)).

## Schnellstart

1. Kameramodul bestimmen (siehe [oben](#welche-kamera-habe-ich)): Rev. A (OV2640), Rev. B (OV3660) oder Rev. C (OV5640).
2. Die passende Druckplatte `Hivora_Sense_Druckplatte_A1mini_<Kamera>_V120.3mf` in Bambu Studio öffnen
   oder die einzelnen STL-Dateien für den eigenen Drucker slicen.
3. In PETG mit 0,16 mm Schichthöhe drucken. Kameragehäusehälften und Ständer brauchen Stützen (Tree, nur auf dem Druckbett), die übrigen Teile nicht.
4. Die Teile nach der Aufbauanleitung zusammenbauen ([Englisch](https://docs.hivora.eu/en/sense/montage.html) · [Deutsch](https://docs.hivora.eu/de/sense/montage.html)).

Fragen, Druckergebnisse und Ideen gerne im [Forum](https://hivora.discourse.group/).

## Lizenz

GNU General Public License v3, siehe [LICENSE](LICENSE).
