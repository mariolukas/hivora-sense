# Changelog – Hivora Sense 3D files

**English** · [Deutsch](CHANGELOG.de.md)

Changes to the mechanical design, newest first. Only the print files of the current version are
published in this repository. Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [V120] – Snap-fit, printed lying flat (current) – 2026-10-27 … 2026-12-30

### 2026-12-30
- One print plate per camera module (OV2640, OV3660, OV5640) instead of separate REV A/B plates. Each
  plate holds the full set plus the matching stand and focus tool.
- All stands lie parallel to the plate edges; the REV A stand is no longer placed at 45°.
- The plates use the roof with the Hivora logo.
- Published the print files of V120 in this repository.
- Supports (tree, on build plate only) enabled on the plates for the camera housing halves and the stand.
  They are needed for these parts.

### 2026-12-29
- Focus tool for the OV2640 lens (REV A).
- Roof with a raised Hivora logo on top of the dome (`01b_dach_logo_V120.stl`).
- Versioned file names, scheme `NN_name_VNNN`: part number, part name, design version.
- Only one camera housing remains: the one with the heat sink opening and the tight antenna clip.

### 2026-12-20
- Focus tool for the OV5640 lens and a longer focus grip for the OV3660 lens.

### 2026-12-18 / 19
- Counterbore with a 45° chamfer around the lens bore, so the focus tool reaches the lens while the
  camera sits in the housing.

### 2026-12-11
- Stand REV A for the OV2640 camera, 20.5 mm taller than the normal stand for the OV3660 and OV5640 cameras.
- Print plates for the Bambu Lab A1 mini.
- Narrower antenna clip, so the thin antenna is pressed against the front wall.

### 2026-11-13
- Larger lid opening (10.6 × 10.4 mm) for a 10 × 10 mm heat sink on the XIAO board.

### 2026-11-12
- The camera chamber fits both the original XIAO camera module and the OV5640 120° module.

### 2026-10-27 – first V120
- The camera housing halves print lying flat on their outer face.
- Dovetail with 45° flanks and one fixed latch nose holds the housing in the stand.
- Stand arm with fillet and two ribs.
- Spring tongue in the top of the left housing half joins the two halves.
- Antenna clip on the front face of the right half, LED windows thinned from the inside.
- The lens axis sits exactly on the pot axis.

## [V100] – Camera box with sliding lid – 2026-10-27

- One-piece camera box with a sliding lid instead of two housing halves. Not pursued further.

## [V090] – Snap-fit – 2026-10-26

- Camera clip removed: the housing slides into a dovetail slot on the stand.
- Thinner side walls and light slots, so the LEDs are visible.

## [V080] – Parametric rebuild – 2026-10-23

- Complete parametric rebuild of the earlier design (v7). Base, lid ring, cup lid and wick are
  shared by all later versions.

## Before V080 – original wick bait station designs – 2026-05 … 2026-10

- First prototypes: round roof, camera case halves with clip, stand REV A and REV B, lid rings and base.
