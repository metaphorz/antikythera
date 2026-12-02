# Antikythera Mechanism — Full UCL Cosmos Simulation

**Live Interactive Demo (GitHub Pages):** https://metaphorz.github.io/antikythera/

A self-contained, single-file interactive HTML/CSS/JS simulation of the **entire 7-body Hellenistic Cosmos** from the UCL Antikythera Research Team's reconstruction (*Freeth et al., Scientific Reports 11:5821, 2021*, [DOI: 10.1038/s41598-021-84310-w](https://doi.org/10.1038/s41598-021-84310-w)).

Designed for iPad Safari (touch-first) and desktop browsers with zero external dependencies.

## Celestial Bodies & Gear Trains Modeled
All 7 concentric rings (in Chaldean order outward from central Earth `Γῆ`) orbit simultaneously on the **Front Cosmos Dial** using the traditional gemstone markers from an ancient Greek astrologer's *pinax*, while the **Base Machine** lets you inspect and turn each body's dedicated gear train:

| Body (Greek) | Pinax Marker | Period Relation | Gear Train (UCL Fig. 3f / Frag. A) |
| --- | --- | --- | --- |
| **Moon** (`Σελήνη`) | Rotating Silver/Black Phase Sphere | 254 sid. / 235 syn. in 19 yr | `64 ~ 38 + 48 ~ 24 + 127 ~ 32` + `k1(50)/k2(50)` on `e3(223)` |
| **Mercury** (`Ἑρμῆς`) | Turquoise | 1,513 synodic in 480 yr | `51(fixed) ~ 72 + 89 ~ 40(idler) ~ 20` |
| **Venus** (`Ἀφροδίτη`) | Lapis Lazuli veined with Gold | 289 synodic in 462 yr | `51(fixed) ~ 44 + 34 ~ 26(idler) ~ 63 (Fragment D r1)` |
| **Sun** (`Ἥλιος`) | Gold Sphere | 1 tropical year (`365.2422 d`) | `b1(224)` + Hipparchus Solar Anomaly (`e = 1/24`) |
| **Mars** (`Ἄρης`) | Reddish Onyx | 133 synodic / 151 sid. in 284 yr | `56(shared) ~ 64 + 38 ~ 24 ~ 71` (indirect) |
| **Jupiter** (`Ζεύς`) | Whitish Crystalline Stone | 315 synodic / 29 sid. in 344 yr | `56(shared) ~ 64 + 45 ~ 24 ~ 43` (indirect) |
| **Saturn** (`Κρόνος`) | Obsidian | 427 synodic / 15 sid. in 442 yr | `56(shared) ~ 52 + 61 ~ 24 ~ 68` (indirect) |

Also includes the **Lunar Nodes ("Dragon Hand")** precessing retrograde every `18.61` years for eclipse alignment.

## Interactive Features
- **3D Machine View → Click-to-Close-Up**: Opens on the 3D bronze-and-timber housing with corner pillars, revolving side 48-tooth contrate crank (`a1`), and floating translucent front Cosmos bezel; click the internal gearwork to smoothly glide closer.
- **Zoomable, 3D-Rotatable & X-Ray Semitransparent**: Pinch/scroll zoom, 3D yaw & tilt orbit, adjustable X-Ray opacity / Ghost mode, velocity vector overlays, and a collapsible live **Figure 6** layer & nested coaxial tube cross-section.
- **Hover & Click Identification + Interactive Geartrain Diagram**: Hover or click any gear, pin, slotted arm, housing component, constellation, or gemstone bead to identify it (clicking a gemstone bead on the Cosmos Dial switches directly to its gear train), plus a linked interactive Fig. 3f / S23 schematic (`#geartrain`).

## Archaeological Note
The Moon's Metonic and eccentric pin-and-slot anomaly gears (`Fragment A`) survive physically in bronze, and Venus is tightly constrained by Fragment D's `63`-tooth gear (`r1`) and the `462`-year Front Cover Inscription (`ΥΞΒ`), alongside Saturn's `442`-year inscription (`ΥΜΒ`). How closely the remaining reconstructed planetary trains match the lost ancient gearing remains an open archaeological question.
