# Hivora Sense – print files

**English** · [Deutsch](LIESMICH.md)

Hivora Sense is an AI camera attachment that detects Asian hornets (*Vespa velutina*) at wick bait
stations. This repository holds the ready-to-print 3D files of the current design (V120).
The FreeCAD source files are not published here.

## Links

- Documentation: <https://docs.hivora.eu>
  - Assembly guide: [English](https://docs.hivora.eu/en/sense/montage.html) · [Deutsch](https://docs.hivora.eu/de/sense/montage.html)
  - Parts and bought parts: [English](https://docs.hivora.eu/en/sense/material.html) · [Deutsch](https://docs.hivora.eu/de/sense/material.html)
  - 3D printing: [English](https://docs.hivora.eu/en/sense/3d-druck.html) · [Deutsch](https://docs.hivora.eu/de/sense/3d-druck.html)
  - Focusing the camera: [English](https://docs.hivora.eu/en/sense/kamera-einstellen.html) · [Deutsch](https://docs.hivora.eu/de/sense/kamera-einstellen.html)
  - Software and firmware: [English](https://docs.hivora.eu/en/sense/software.html) · [Deutsch](https://docs.hivora.eu/de/sense/software.html)
  - Troubleshooting, telling the cameras apart: [English](https://docs.hivora.eu/en/sense/fehlersuche.html#kamera-revision) · [Deutsch](https://docs.hivora.eu/de/sense/fehlersuche.html#kamera-revision)
- Website: <https://hivora.eu>
- Community forum: <https://hivora.discourse.group/>

## Contents

| Path | Content |
|---|---|
| `3D_Files/Konstruktion/v12/Druckdateien/` | Print files of design version V120: one print plate (3MF) per camera module and every part as a single STL |
| `3D_Files/Konstruktion/v12/Druckdateien/README.md` | Which file to print for which camera, material and print settings ([Deutsch](3D_Files/Konstruktion/v12/Druckdateien/LIESMICH.md)) |
| `images/` | Renderings of the parts and print plates, photos of the camera modules |
| `CHANGELOG.md` | Changes to the design, by version ([Deutsch](CHANGELOG.de.md)) |
| `LICENSE` | GNU General Public License v3 |

## Download

All files for one camera as a ZIP (print plate and all parts as STL), from the [latest release](https://github.com/mariolukas/hivora-sense/releases/latest):

- Rev. A, OV2640: [`Hivora_Sense_Druckdateien_OV2640.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV2640.zip)
- Rev. B, OV3660: [`Hivora_Sense_Druckdateien_OV3660.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV3660.zip)
- Rev. C, OV5640: [`Hivora_Sense_Druckdateien_OV5640.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_OV5640.zip)
- All three cameras: [`Hivora_Sense_Druckdateien_alle.zip`](https://github.com/mariolukas/hivora-sense/releases/latest/download/Hivora_Sense_Druckdateien_alle.zip)

## Which camera do I have?

Seeed has changed the camera module of the XIAO ESP32-S3 Sense several times. The stand and the focus
tool must match your camera. The label on the yellow flex cable between camera and board tells you
which one you have.

| Rev. A – OV2640 | Rev. B – OV3660 | Rev. C – OV5640 |
|---|---|---|
| <img src="images/kameras/kameramodul-ov2640-rev-a.jpeg" width="180" alt="Camera module Rev. A: small lens in a tall square holder, the flex cable reads MJY20FF-F3"> | <img src="images/kameras/kameramodul-ov3660-rev-b.jpeg" width="180" alt="Camera module Rev. B: larger lens with a wide ring, the flex cable reads OV3660"> | <img src="images/kameras/kameramodul-ov5640-rev-c.jpeg" width="180" alt="Camera module Rev. C: lens with notches on the rim, the flex cable reads OV5640"> |
| Shipped from 2023 (launch) until mid-2025 | Shipped from mid-2025 | Shipped from about autumn 2026 |
| Flex cable: **MJY20FF-F3** | Flex cable: **OV3660** | Flex cable: **OV5640** (fixed focus) |
| Long stand, focus tool OV2640, plate `…_OV2640_V120.3mf` | Normal stand, focus grip OV3660, plate `…_OV3660_V120.3mf` | Normal stand, focus tool OV5640, plate `…_OV5640_V120.3mf` |

The dates are approximate. Seeed replaced the OV2640 with the OV3660 on 30 June 2025 ([PCN20250630-010](https://files.seeedstudio.com/wiki/SeeedStudio-XIAO-ESP32S3/res/PCN-XIAO_ESP32-S3_Sense_Series_Camera_Upgrade.pdf)); the switch to the OV5640 has no change notice and is only documented in the [Seeed wiki](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) since October 2026. During each changeover, and from older dealer stock, boards may still come with the previous camera, so always check the label on the flex cable.

## Print plates (Bambu Studio, A1 mini)

One plate per camera module, with all parts for one Hivora Sense in print orientation. PETG, 0.16 mm layer height, about 3 h. The camera housing halves and the stand need supports (tree, on build plate only); they are already enabled on the plates. Re-slice the plate in Bambu Studio before printing.

| Camera | Print plate |
|---|---|
| **Rev. A**<br>OV2640 | <img src="images/druckplatten/druckplatte-ov2640.webp" width="400" alt="Print plate OV2640"><br>[`Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV2640_V120.3mf)<br>long stand, focus tool OV2640 |
| **Rev. B**<br>OV3660 | <img src="images/druckplatten/druckplatte-ov3660.webp" width="400" alt="Print plate OV3660"><br>[`Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV3660_V120.3mf)<br>normal stand, focus grip OV3660 |
| **Rev. C**<br>OV5640 | <img src="images/druckplatten/druckplatte-ov5640.webp" width="400" alt="Print plate OV5640"><br>[`Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf`](3D_Files/Konstruktion/v12/Druckdateien/Hivora_Sense_Druckplatte_A1mini_OV5640_V120.3mf)<br>normal stand, focus tool OV5640 |

## Parts list

Every part as a single STL, already in print orientation. Click a file name to open it on GitHub; the download button is at the top right of the file view.

| Picture | Part | File | Qty |
|---|---|---|---|
| <img src="images/teile/standfuss.webp" width="110" alt="Base"> | Base | [`11_standfuss_V080.stl`](3D_Files/Konstruktion/v12/Druckdateien/11_standfuss_V080.stl) | 1 |
| <img src="images/teile/deckelring.webp" width="110" alt="Lid ring (print upside down, eyelets on the bed)"> | Lid ring (print upside down, eyelets on the bed) | [`10_deckelring_V080.stl`](3D_Files/Konstruktion/v12/Druckdateien/10_deckelring_V080.stl) | 1 |
| <img src="images/teile/staender.webp" width="110" alt="Normal stand for camera Rev. B (OV3660) and Rev. C (OV5640)"> | Normal stand for camera Rev. B (OV3660) and Rev. C (OV5640)<br><sub>Boards shipped from mid-2025</sub> | [`03_staender_V120_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/03_staender_V120_Drucklage.stl) | 1 (OV3660, OV5640) |
| <img src="images/teile/staender.webp" width="110" alt="Long stand for camera Rev. A (OV2640), 20.5 mm taller"> | Long stand for camera Rev. A (OV2640), 20.5 mm taller<br><sub>Boards shipped from 2023 (launch) until mid-2025</sub> | [`03_staender_REV_A_V120_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/03_staender_REV_A_V120_Drucklage.stl) | 1 (OV2640) |
| <img src="images/teile/kameragehaeuse_links.webp" width="110" alt="Camera housing, left half"> | Camera housing, left half | [`02_kameragehaeuse_V120_links_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/02_kameragehaeuse_V120_links_Drucklage.stl) | 1 |
| <img src="images/teile/kameragehaeuse_rechts.webp" width="110" alt="Camera housing, right half (antenna clip)"> | Camera housing, right half (antenna clip) | [`02_kameragehaeuse_V120_rechts_Drucklage.stl`](3D_Files/Konstruktion/v12/Druckdateien/02_kameragehaeuse_V120_rechts_Drucklage.stl) | 1 |
| <img src="images/teile/dach.webp" width="110" alt="Roof with Hivora logo (5 mm brim)"> | Roof with Hivora logo (5 mm brim) | [`01b_dach_logo_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/01b_dach_logo_V120.stl) | 1 |
| <img src="images/teile/fokuswerkzeug_ov2640.webp" width="110" alt="Focus tool OV2640: grip disc with notches, shaft and sleeve with four small teeth inside its pocket and a sight hole in the middle"> | Focus tool OV2640<br><sub>Rev. A, shipped from 2023 (launch) until mid-2025</sub> | [`90_fokuswerkzeug_OV2640_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/90_fokuswerkzeug_OV2640_V120.stl) | 1 (OV2640) |
| <img src="images/teile/fokusgriff_ov3660.webp" width="110" alt="Focus grip OV3660"> | Focus grip OV3660<br><sub>Rev. B, shipped from mid-2025</sub> | [`92_fokusgriff_OV3660_lang_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/92_fokusgriff_OV3660_lang_V120.stl) | 1 (OV3660) |
| <img src="images/teile/fokuswerkzeug_ov5640.webp" width="110" alt="Focus tool OV5640"> | Focus tool OV5640<br><sub>Rev. C, shipped from about autumn 2026</sub> | [`91_fokuswerkzeug_OV5640_V120.stl`](3D_Files/Konstruktion/v12/Druckdateien/91_fokuswerkzeug_OV5640_V120.stl) | 1 (OV5640) |

You need **one** stand and **one** focus tool, matching your camera. Bought parts (cup, XIAO ESP32-S3 Sense, microSD card, cable) are listed under parts and bought parts ([English](https://docs.hivora.eu/en/sense/material.html) · [Deutsch](https://docs.hivora.eu/de/sense/material.html)).

## Quick start

1. Find out which camera module you have (see [above](#which-camera-do-i-have)): Rev. A (OV2640), Rev. B (OV3660) or Rev. C (OV5640).
2. Open the matching print plate `Hivora_Sense_Druckplatte_A1mini_<camera>_V120.3mf` in Bambu Studio,
   or slice the single STL files for your printer.
3. Print in PETG at 0.16 mm layer height. Camera housing halves and stand need supports (tree, on build plate only), the other parts print without.
4. Assemble the parts following the assembly guide ([English](https://docs.hivora.eu/en/sense/montage.html) · [Deutsch](https://docs.hivora.eu/de/sense/montage.html)).

Questions, print results and ideas are welcome in the [forum](https://hivora.discourse.group/).

## License

GNU General Public License v3, see [LICENSE](LICENSE).
