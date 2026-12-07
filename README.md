<div align="center">
  <p>
    <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="README.pl.md">🇵🇱 Polski</a>
  </p>

  <img src="assets/renders/hero-pcb-render.png" alt="Discrete Class AB Audio Amplifier — Concept PCB Render" width="900" />
  <br />
  <sub><em>Conceptual 2-layer PCB render based on the Autodesk Eagle layout</em></sub>

  <h1>Discrete Class AB Audio Amplifier</h1>
  <p>
    <strong>A compact, single-supply discrete transistor Class AB audio output stage with diode-ladder biasing, LTspice transient &amp; AC verification, and a 2-layer Autodesk Eagle PCB layout.</strong>
  </p>

  <p>
    <a href="#circuit-architecture--bom"><img src="https://img.shields.io/badge/Topology-Class_AB_Push--Pull-3b82f6.svg?style=for-the-badge" alt="Class AB Push-Pull" /></a>
    <a href="#ltspice-simulation-results"><img src="https://img.shields.io/badge/Simulation-LTspice-10b981.svg?style=for-the-badge" alt="LTspice" /></a>
    <a href="#eagle-schematic--pcb-layout"><img src="https://img.shields.io/badge/PCB-Autodesk_Eagle-f59e0b.svg?style=for-the-badge" alt="Eagle PCB" /></a>
    <a href="docs/technical-overview.md"><img src="https://img.shields.io/badge/Docs-Technical_Overview-6366f1.svg?style=for-the-badge" alt="Technical Overview" /></a>
  </p>
</div>

---

## Table of Contents

- [Overview & Design Goals](#overview--design-goals)
- [Why Class AB?](#why-class-ab)
- [Circuit Architecture & BOM](#circuit-architecture--bom)
- [LTspice Simulation Results](#ltspice-simulation-results)
- [Eagle Schematic & PCB Layout](#eagle-schematic--pcb-layout)
- [Design Notes & Future Revisions](#design-notes--future-revisions)
- [Repository Structure](#repository-structure)
- [Further Reading & Docs](#further-reading--docs)

---

## Overview & Design Goals

This project implements a **discrete complementary Class AB audio amplifier stage** designed around a matched BJT pair (`2N3904` / `2N3906`) and a two-diode bias ladder (`1N4148`). Rather than relying on an integrated amplifier IC, the circuit demonstrates how a minimal discrete push-pull topology bridges Class A linearity and Class B power efficiency.

### Design Targets

- **Clean zero-crossing behavior:** Eliminate the dead-zone crossover distortion inherent to unbiased Class B push-pull stages.
- **High power efficiency:** Minimize quiescent current draw compared to Class A while driving a `100 Ω` load.
- **Full audible bandwidth:** Maintain flat response across the `20 Hz – 20 kHz` human hearing range and beyond.
- **Single-supply operation:** Run cleanly from a `10 V` DC rail using a `5 V` mid-rail reference (`zasilanie2`).

---

## Why Class AB?

![Output Stage Conduction Classes Comparison](assets/diagrams/amplifier-classes-comparison.png)

| Class | Conduction Angle | Quiescent Current | Linearity / Crossover | Efficiency Trade-off |
| --- | --- | --- | --- | --- |
| **Class A** | `360°` (full cycle) | High (continuous bias) | Very high linearity, no crossover notch | Low efficiency due to constant DC dissipation |
| **Class B** | `180°` (half cycle per device) | Zero | Pronounced crossover dead-zone (~`±0.7 V` `V_BE`) | High efficiency, degraded low-level audio quality |
| **Class AB** | `>180°` (controlled overlap) | Small (`I_biased`) | Smooth handover across zero crossing | High efficiency (~`78%` theoretical max, `82.37%` simulated) |

By placing two forward-biased `1N4148` silicon diodes (`D1`, `D2`) between the bases of `Q2` and `Q1`, the `~1.4 V` drop across the diode string pre-biases both base-emitter junctions near the threshold of conduction. Small signals centered around the `~5.1 V` midpoint are amplified by both transistors simultaneously, while larger swings smoothly hand off to the upper NPN (`Q2`) or lower PNP (`Q1`) device.

---

## Circuit Architecture & BOM

<p align="center">
  <img src="assets/diagrams/circuit-schematic.png" alt="Class AB Complementary Output Stage Schematic" width="880" />
</p>

LTspice schematic file: [`simulation/WzmacniaczABprojekt.asc`](simulation/WzmacniaczABprojekt.asc)

### Bill of Materials & Node Map

| Ref | Part / Value | Net / Connection | Function |
| --- | --- | --- | --- |
| `V1` | `10 V` DC | `zasilanie` → `GND` | Main DC supply rail |
| `V3` | `5 V` DC | `zasilanie2` → `GND` | Mid-rail reference for single-supply load return |
| `V2` | `SINE(0 0.5 100 1m)` / `AC 1` | `sygnal` → `GND` | Input test source (`0.5 V` peak, `100 Hz`, `1 ms` start delay) |
| `C1` | `10 µF` | `sygnal` → `Ubias` | Input AC-coupling / DC-blocking capacitor |
| `R1`, `R2` | `1 kΩ` | `zasilanie` → `Ut2`, `Ut1` → `GND` | Bias ladder pull-up and pull-down resistors |
| `D1`, `D2` | `1N4148` | `Ut2` → `Ubias` → `Ut1` | Diode biasing string providing ~`±0.7 V` base offsets |
| `Q2` | `2N3904` (NPN) | C: `zasilanie`, B: `Ut2`, E: `Uout` | Upper output stage transistor |
| `Q1` | `2N3906` (PNP) | Output / `GND` (`Ut1` base) | Lower complementary output stage transistor |
| `R3` | `100 Ω` | `Uout` → `zasilanie2` | Output load resistor |

---

## LTspice Simulation Results

### 1. Bias Point & Conduction Overlap (`.tran 25m`)

The upper base node (`Ut2`) tracks approximately `+0.7 V` above `Ubias` (~`5.1 V`), while the lower base node (`Ut1`) sits approximately `-0.7 V` below it. Base currents `Ib(Q1)` and `Ib(Q2)` show alternating half-cycle drive with a small quiescent bias current when no input signal is present—much lower than Class A, yet sufficient to eliminate the Class B dead zone.

| Bias & Signal Node Voltages | Base & Load Currents |
| :---: | :---: |
| ![LTspice Bias Overlap](assets/images/ltspice-bias-overlap.png) | ![LTspice Base Currents](assets/images/ltspice-base-currents.png) |

### 2. Output Linearity & Zero-Crossing Smoothness

Measuring `V(uout)` across the `100 Ω` load confirms a smooth, continuous sinusoidal output centered around `~5.08 V` with no visible crossover notch:

<p align="center">
  <img src="assets/images/ltspice-output-waveform.png" alt="LTspice Output Voltage Waveform" width="840" />
</p>

### 3. Frequency Response (`.ac oct 300 1Hz 10000000meg`)

AC sweep analysis confirms full coverage of the audible spectrum (`20 Hz – 20 kHz`) and wide high-frequency margin in the idealized model:

| Parameter | Measured Result | Cursor Readout / Notes |
| --- | --- | --- |
| **Lower cutoff (`f_d`)** | `18.45 Hz` | Cursor 1: `18.458 Hz`, `-8.86 dB`, phase `65.53°` (high-pass pole set by `C1 = 10 µF`) |
| **Upper cutoff (`f_g`)** | `5.15 GHz` | Cursor 2: `5.155 GHz`, `-8.82 dB`, phase `-65.41°` (without PCB parasitics) |
| **Phase shift (`-3 dB` span)** | `131°` | Cursor delta: `-130.93°` |

<p align="center">
  <img src="assets/images/ltspice-frequency-response.png" alt="LTspice AC Frequency Response" width="840" />
</p>

### 4. Power & Simulated Efficiency (`.tran 50m`)

Comparing the simulated power waveforms `V(zasilanie,N001)*I(R1)` and `V(zasilanie2)*I(V3)` yields:

$$\eta = \frac{P_{\text{out}}}{P_{\text{in}}} = \frac{22.9\text{ mW}}{27.8\text{ mW}} = 82.37\%$$

<p align="center">
  <img src="assets/images/ltspice-efficiency-power.png" alt="LTspice Power and Efficiency Waveforms" width="840" />
</p>

---

## Eagle Schematic & PCB Layout

The circuit was captured and routed in **Autodesk Eagle** as a compact 2-layer PCB combining through-hole components (`TO-92` transistors, `DO35-7` axial `1N4148` diodes, axial `100 Ω` load resistor `R3`) with SMD passives (`R1`, `R2`, `C1`).

| Eagle Schematic | Eagle 2-Layer PCB |
| :---: | :---: |
| ![Eagle Schematic](assets/images/eagle-schematic.png) | ![Eagle PCB Layout](assets/images/eagle-pcb.png) |

---

## Design Notes & Future Revisions

Before spinning physical boards from the Eagle capture, keep these hardware checks in mind:

1. **Swap `Q2` Symbol/Footprint in Eagle:** In the captured Eagle schematic and board (`eagle-schematic.png` / `eagle-pcb.png`), `Q2` was placed using the `2N3906` part. Update `Q2` to `2N3904` (NPN) and verify TO-92 pin ordering (`E-B-C`) before Gerber export.
2. **PNP (`Q1`) Orientation & Stage Gain:** In a standard complementary emitter-follower Class AB output stage, voltage gain is near unity (`≤ 0 dB`, consistent with the `-1 dB` passband on the AC Bode plot), and `Q1` (PNP) connects its emitter to `Uout` and collector to `GND`. If voltage gain > `0 dB` is desired in hardware, prepend a common-emitter pre-amplifier / driver stage ahead of `C1`.
3. **Reference LTspice Capture:** The unedited LTspice schematic screenshot is preserved in [`assets/images/ltspice-schematic.png`](assets/images/ltspice-schematic.png).

---

## Repository Structure

```text
.
├── assets/
│   ├── diagrams/
│   │   ├── amplifier-classes-comparison.png
│   │   ├── amplifier-classes-comparison.pl.png
│   │   ├── circuit-schematic.png
│   │   └── circuit-schematic.svg
│   ├── images/
│   │   ├── eagle-pcb.png
│   │   ├── eagle-schematic.png
│   │   ├── ltspice-base-currents.png
│   │   ├── ltspice-bias-overlap.png
│   │   ├── ltspice-efficiency-power.png
│   │   ├── ltspice-frequency-response.png
│   │   ├── ltspice-output-waveform.png
│   │   └── ltspice-schematic.png
│   └── renders/
│       ├── hero-pcb-render.png
│       └── hero-pcb-render.svg
├── docs/
│   ├── technical-overview.md                  # Extended technical overview (EN)
│   └── technical-overview.pl.md               # Extended technical overview (PL)
├── simulation/
│   └── WzmacniaczABprojekt.asc                # LTspice schematic
├── README.md                                  # English documentation (default)
└── README.pl.md                               # Polish documentation
```

---

## Further Reading & Docs

- 🇬🇧 [`docs/technical-overview.md`](docs/technical-overview.md) — Extended Circuit & Simulation Notes *(English)*
- 🇵🇱 [`docs/technical-overview.pl.md`](docs/technical-overview.pl.md) — Rozszerzony opis techniczny układu *(Polski)*
- Electronics Tutorials — *Class AB Amplifier*: https://www.electronics-tutorials.ws/amplifier/class-ab-amplifier.html
