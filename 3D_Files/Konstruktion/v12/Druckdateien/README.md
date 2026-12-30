# Hivora Sense – print files (design version V120)

**English** · [Deutsch](LIESMICH.md)

Ready-to-print files for the Hivora Sense camera attachment. All parts are already in print
orientation. Pictures of every part: [main README](../../../../README.md).

**Material and settings:** PETG, 0.16 mm layer height. The camera housing halves and the stand need
supports (tree, on build plate only); the plates have them enabled. All other parts print without supports. A full plate takes about 3 h
on a Bambu Lab A1 mini.

## Which camera do I have?

| Camera | Module | Stand |
|---|---|---|
| Rev. A | OV2640 | `03_staender_REV_A`, the long stand (20.5 mm taller) |
| Rev. B | OV3660 | `03_staender`, the normal stand |
| Rev. C | OV5640 | `03_staender`, the normal stand |

Photos of the flex cables to tell the cameras apart: [main README](../../../../README.md#which-camera-do-i-have).

## Print plates (Bambu Studio, A1 mini)

One plate per camera module. Each plate holds roof, base, lid ring, the matching stand, both camera
housing halves and the focus tool for that camera. The roof carries the Hivora logo.
All stands lie parallel to the plate edges.

| File | Content |
|---|---|
| `Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf` | Rev. A: long stand, focus tool OV2640 |
| `Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf` | Rev. B: normal stand, focus grip OV3660 |
| `Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf` | Rev. C: normal stand, focus tool OV5640 |

Slice the plate again in Bambu Studio before printing; the preview images in the files may be outdated.

## Single parts (STL)

| File | Part |
|---|---|
| `01b_dach_logo_V120.stl` | Roof with raised Hivora logo, print with a 5 mm brim |
| `02_kameragehaeuse_V120_links_Drucklage.stl` | Camera housing, left half |
| `02_kameragehaeuse_V120_rechts_Drucklage.stl` | Camera housing, right half |
| `03_staender_V120_Drucklage.stl` | Normal stand for Rev. B (OV3660) and Rev. C (OV5640) |
| `03_staender_REV_A_V120_Drucklage.stl` | Long stand for Rev. A (OV2640) |
| `10_deckelring_V080.stl` | Lid ring, upside down (eyelets on the bed) |
| `11_standfuss_V080.stl` | Base |
| `90_fokuswerkzeug_OV2640_V120.stl` | Focus tool for the OV2640 lens (Rev. A) |
| `91_fokuswerkzeug_OV5640_V120.stl` | Focus tool for the OV5640 lens (Rev. C) |
| `92_fokusgriff_OV3660_lang_V120.stl` | Focus grip for the OV3660 lens (Rev. B) |

The focus tools adjust the lens while the camera sits in the housing. How to focus the camera:
[English](https://docs.hivora.eu/en/sense/kamera-einstellen.html) · [Deutsch](https://docs.hivora.eu/de/sense/kamera-einstellen.html).

## File names

`NN_name_VNNN`: part number, part name, design version. `V120` is the current design. Base and lid
ring have not changed since `V080` and keep that version number.
