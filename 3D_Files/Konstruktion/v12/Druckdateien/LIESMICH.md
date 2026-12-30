# Hivora Sense – Druckdateien (Konstruktion V120)

[English](README.md) · **Deutsch**

Druckfertige Dateien für den Kameraaufsatz Hivora Sense. Alle Teile liegen schon in Drucklage. Bilder aller Teile: [Haupt-LIESMICH](../../../../LIESMICH.md).

**Material und Einstellungen:** PETG, 0,16 mm Schichthöhe. Die Kameragehäusehälften und der Ständer
brauchen Stützen (Tree, nur auf dem Druckbett); auf den Platten sind sie eingeschaltet. Alle anderen
Teile drucken ohne Stützen. Eine volle Platte dauert
auf dem Bambu Lab A1 mini etwa 3 h.

## Welche Kamera habe ich?

| Kamera | Modul | Ständer |
|---|---|---|
| Rev. A | OV2640 | `03_staender_REV_A`, der lange Ständer (20,5 mm höher) |
| Rev. B | OV3660 | `03_staender`, der normale Ständer |
| Rev. C | OV5640 | `03_staender`, der normale Ständer |

Fotos der Flachbandkabel zum Unterscheiden der Kameras: [Haupt-LIESMICH](../../../../LIESMICH.md#welche-kamera-habe-ich).

## Druckplatten (Bambu Studio, A1 mini)

Je Kameramodul eine Platte. Jede Platte enthält Dach, Standfuß, Deckelring, den passenden Ständer,
beide Kameragehäusehälften und das Fokuswerkzeug für diese Kamera. Auf den Platten liegt das Dach mit
Logo. Alle Ständer liegen parallel zu den Plattenkanten.

| Datei | Inhalt |
|---|---|
| `Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf` | Rev. A: langer Ständer, Fokuswerkzeug OV2640 |
| `Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf` | Rev. B: normaler Ständer, Fokusgriff OV3660 |
| `Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf` | Rev. C: normaler Ständer, Fokuswerkzeug OV5640 |

Die Platte vor dem Druck in Bambu Studio neu slicen, die Vorschaubilder in den Dateien können veraltet sein.

## Einzelteile (STL)

| Datei | Teil |
|---|---|
| `01b_dach_logo_V120.stl` | Dach mit erhabenem Hivora-Logo, mit 5 mm Brim drucken |
| `02_kameragehaeuse_V120_links_Drucklage.stl` | Kameragehäuse, linke Hälfte |
| `02_kameragehaeuse_V120_rechts_Drucklage.stl` | Kameragehäuse, rechte Hälfte |
| `03_staender_V120_Drucklage.stl` | Normaler Ständer für Rev. B (OV3660) und Rev. C (OV5640) |
| `03_staender_REV_A_V120_Drucklage.stl` | Langer Ständer für Rev. A (OV2640) |
| `10_deckelring_V080.stl` | Deckelring, umgedreht (Ösen auf dem Druckbett) |
| `11_standfuss_V080.stl` | Standfuß |
| `90_fokuswerkzeug_OV2640_V120.stl` | Fokuswerkzeug für das OV2640-Objektiv (Rev. A) |
| `91_fokuswerkzeug_OV5640_V120.stl` | Fokuswerkzeug für das OV5640-Objektiv (Rev. C) |
| `92_fokusgriff_OV3660_lang_V120.stl` | Fokusgriff für das OV3660-Objektiv (Rev. B) |

Mit den Fokuswerkzeugen stellst du das Objektiv bei eingebauter Kamera scharf. Anleitung:
[Englisch](https://docs.hivora.eu/en/sense/kamera-einstellen.html) · [Deutsch](https://docs.hivora.eu/de/sense/kamera-einstellen.html).

## Dateinamen

`NN_name_VNNN`: Teilenummer, Teilename, Konstruktionsversion. `V120` ist die aktuelle Konstruktion.
Standfuß und Deckelring sind seit `V080` unverändert und behalten diese Versionsnummer.
