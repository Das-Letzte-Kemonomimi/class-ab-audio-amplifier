<div align="center">
  <p>
    <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="technical-overview.pl.md">🇵🇱 Polski</a> &nbsp;|&nbsp; <a href="../README.md">← Back to README</a>
  </p>
</div>

# Technical Overview — Discrete Class AB Audio Amplifier

This document expands on the circuit theory, biasing design, simulation methodology, and layout considerations behind the discrete Class AB audio amplifier.

---

## 1. Operating Principle & Diode Biasing

In a basic complementary push-pull stage (Class B), the NPN and PNP transistors only begin conducting once the input signal exceeds their base-emitter forward voltage drop ($V_{BE} \approx 0.65\text{–}0.7\text{ V}$). Signals within the $[-0.7\text{ V}, +0.7\text{ V}]$ window fall inside a dead zone where neither device conducts, creating audible **crossover distortion**—especially noticeable at low listening levels.

To eliminate this dead zone without incurring the heavy continuous DC power draw of Class A operation, this design places two series silicon diodes (`D1`, `D2` — `1N4148`) between the transistor bases, fed by symmetric `1 kΩ` bias resistors (`R1`, `R2`) from the `10 V` rail to ground:

- **Quiescent midpoint (`Ubias`):** With equal `1 kΩ` resistors and symmetric diode drops, the bias midpoint sits near `~5.1 V`.
- **Upper base offset (`Ut2`):** Forward drop across `D1` raises `Ut2` by approximately `+0.7 V` above `Ubias`.
- **Lower base offset (`Ut1`):** Forward drop across `D2` lowers `Ut1` by approximately `-0.7 V` below `Ubias`.
- **Quiescent overlap (`I_biased`):** Both transistors remain lightly biased near conduction, so small signals are amplified linearly across the zero crossing before each transistor takes over its respective half-cycle.

---

## 2. Single-Supply Architecture & AC Coupling

Instead of a split `±5 V` dual power supply, the stage runs from a single `10 V` DC source (`V1`) paired with a `5 V` mid-rail reference (`V3`, `zasilanie2`) at the load return:

- **DC isolation:** Input capacitor `C1` (`10 µF`) blocks DC offset between the signal source (`V2`) and the `~5.1 V` input bias node (`Ubias`).
- **High-pass corner frequency:** Together with the parallel input impedance of the bias ladder and transistor bases, `C1` sets the lower `-3 dB` cutoff at `f_d = 18.45 Hz`, preserving the full audible bass spectrum (`≥ 20 Hz`).
- **Load coupling:** Connecting the `100 Ω` load `R3` to the `5 V` midpoint (`zasilanie2`) avoids a large output DC-blocking capacitor in simulation while centering the swing around `~5 V`.

---

## 3. Simulation Summary (LTspice)

| Analysis Type | Directive | Key Findings |
| --- | --- | --- |
| **Transient (Bias & Linearity)** | `.tran 25m` | `Ut2 ≈ Ubias + 0.7 V`, `Ut1 ≈ Ubias − 0.7 V`; smooth sinusoidal `V(uout)` across `R3` with no crossover notch; alternating `Ib(Q1)` / `Ib(Q2)` conduction with minimal quiescent current |
| **AC Frequency Sweep** | `.ac oct 300 1Hz 10000000meg` | Lower `-3 dB` cutoff `f_d = 18.45 Hz` (`65.53°` phase); upper `-3 dB` cutoff `f_g = 5.15 GHz` (`-65.41°` phase); `131°` total phase delta across the passband |
| **Transient Power & Efficiency** | `.tran 50m` | Comparing `V(zasilanie,N001)*I(R1)` and `V(zasilanie2)*I(V3)` yields `η = 22.9 mW / 27.8 mW = 82.37%` |

---

## 4. PCB & Hardware Checklist

When transitioning this circuit from simulation to a physical board:

1. **Transistor pairing:** Verify `Q2` uses an NPN `2N3904` and `Q1` uses a PNP `2N3906` with collector/emitter orientation matching the complementary emitter-follower topology (`Q2` collector to `+10 V`, emitters tied to `Uout`, `Q1` collector to `GND`).
2. **Thermal coupling:** Mount `D1` and `D2` close to `Q1` and `Q2` on the PCB so diode forward-voltage temperature drift tracks transistor `V_BE` drift and prevents thermal runaway.
3. **Pre-amplification:** Because a complementary emitter follower provides current gain with near-unity voltage gain (`≤ 0 dB`), add an upstream voltage-gain stage if driving low-level line sources.
