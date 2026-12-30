# Hivora Sense – print files (design version V120)

Ready-to-print files for the Hivora Sense camera attachment. All parts are already in print
orientation and print without supports.

**Material and settings:** PETG, 0.16 mm layer height, no supports. A full plate takes about 3 h
on a Bambu Lab A1 mini.

## Which camera do I have?

| Revision | Camera module | Stand |
|---|---|---|
| REV A | OV2640 | `03_staender_REV_A` (20.5 mm taller) |
| REV B | OV3660 or OV5640 | `03_staender` |

## Print plates (Bambu Studio, A1 mini)

One plate per camera module. Each plate holds roof, base, lid ring, the matching stand, both camera
housing halves and the focus tool for that camera. The roof on the plates is the one with the logo. All stands lie parallel to the plate edges.

| File | Content |
|---|---|
| `Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf` | REV A: stand REV A, focus tool OV2640 |
| `Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf` | REV B: stand, focus grip OV3660 |
| `Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf` | REV B: stand, focus tool OV5640 |

Slice the plate again in Bambu Studio before printing; the preview images in the files may be outdated.

## Single parts (STL)

| File | Part |
|---|---|
| `01_dach_V120.stl` | Roof without logo |
| `01b_dach_logo_V120.stl` | Roof with raised Hivora logo (the roof on the plates) |
| `02_kameragehaeuse_V120_links_Drucklage.stl` | Camera housing, left half |
| `02_kameragehaeuse_V120_rechts_Drucklage.stl` | Camera housing, right half |
| `03_staender_V120_Drucklage.stl` | Stand REV B |
| `03_staender_REV_A_V120_Drucklage.stl` | Stand REV A |
| `90_fokuswerkzeug_OV2640_V120.stl` | Focus tool for the OV2640 lens (REV A) |
| `91_fokuswerkzeug_OV5640_V120.stl` | Focus tool for the OV5640 lens (REV B) |
| `92_fokusgriff_OV3660_lang_V120.stl` | Focus grip for the OV3660 lens (REV B) |

The focus tools adjust the lens while the camera sits in the housing. How to focus the camera:
[docs.hivora.eu](https://docs.hivora.eu).

## File names

`NN_name_VNNN`: part number, part name, design version. `V120` is the current design.
