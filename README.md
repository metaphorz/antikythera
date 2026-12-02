# Antikythera Mechanism — Interactive Venus Simulation (UCL Model)

**Live Interactive Demo (GitHub Pages):** https://metaphorz.github.io/antikythera/

A self-contained, single-file interactive HTML/CSS/JS simulation of the **Venus epicyclic gear train** from the UCL Antikythera Research Team's reconstruction (*Freeth et al., Scientific Reports 11:5821, 2021*, [DOI: 10.1038/s41598-021-84310-w](https://doi.org/10.1038/s41598-021-84310-w)).

Designed for iPad Safari (touch-first) and desktop browsers with zero external dependencies.

## Features
- **3D Machine Opening View → Click-to-Close-Up**: Starts on a 3D bronze-and-timber view of the mechanism with corner pillars, revolving side 48-tooth contrate crank (`a1`), and front Cosmos bezel; click the internal gearwork to smoothly glide closer into the Venus gear train.
- **Exact UCL Gear Train (Fig. 3f & S23)**: Simulates `b1 (224t)` carrying `51 (fixed) ~ 44 + 34 ~ 26 (idler) ~ 63 (Fragment D r1)` with phase-locked 60° triangular Antikythera teeth:
  $$\frac{51}{44} \times \frac{34}{26} \times \frac{26}{63} = \frac{289}{462}\text{ synodic cycles/year} \approx 583.88\text{ days}$$
- **Synchronized Front Greek Zodiac Dial (Fig. 6)**: Clockwise Hellenistic zodiac (including `ΧΗΛΑΙ` for Libra) with live apparent retrograde reversal (~42.1 days, −16.2° sweep), stationary point markers (`S₁`, `S₂`), elongation wedge, and live angular velocity telemetry.
- **Zoomable, 3D-Rotatable & X-Ray Semitransparent**: Pinch/scroll zoom, 3D yaw & tilt orbit, adjustable X-Ray opacity / Ghost mode, and a collapsible live **Figure 6** layer & nested coaxial tube cross-section.
- **Hover & Click Identification + Interactive Geartrain Diagram**: Every gear, shaft, pin, slotted arm, housing part, and zodiac constellation is identifiable on mouseover and click, with a linked interactive Fig. 3f / S23 schematic (`#geartrain`).

## Archaeological Note
This simulation accurately models UCL's published mechanical design. Venus is constrained more closely than Mars, Jupiter, or Saturn by surviving evidence—including Fragment A (`b1`), Fragment D's 63-tooth gear (`r1`), and the 462-year Front Cover Inscription (`ΥΞΒ`)—while how closely the reconstruction matches the lost ancient gearing remains an archaeological question.
