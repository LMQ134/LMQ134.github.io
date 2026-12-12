---
title: "5V-to-2.5V Precision LDO Regulator in TSMC 0.18 μm CMOS"
date: 2026-12-08
weight: 3
description: "Full-custom 5V-to-2.5V low-dropout regulator in TSMC 0.18 μm CMOS with deep N-well drift cancellation, Calibre DRC/LVS/Antenna/xRC PEX signoff, bandgap reference, and three-stage buffer extensions."
summary: "Undergraduate thesis in TSMC 0.18 μm CMOS (Cadence Virtuoso, Spectre, Mentor Calibre). Fixed and sized a 5V-to-2.5V LDO with deep N-well feedback matching, completed a 0.0177 mm² full-custom layout passing DRC/LVS/Antenna cleanly, and verified post-layout Calibre xRC PEX across PVT and 1,000-run Monte Carlo (23.0 μA IQ, 87 dB loop gain, 90° PM, 63 dB PSRR)."
tags: ["Analog IC", "LDO", "Cadence Virtuoso", "Spectre", "Calibre PEX", "TSMC 0.18um"]
---

**Sole developer · Oct – Dec 2026 · Cadence Virtuoso IC618, Spectre 18.1, Mentor Calibre, TSMC 0.18 μm CMOS**  
**Undergraduate Thesis, Lanzhou University**

This project covers the full transistor-level flow for a **5 V to 2.5 V low-dropout
linear regulator** in TSMC 0.18 μm CMOS (3.3 V I/O devices), from circuit
debugging and analytical derivation through full-custom physical layout, Calibre
signoff, post-layout xRC extraction, and front-end/back-end system extensions.

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/ldo-architecture.svg" alt="5V-to-2.5V Precision LDO architecture and cascaded bandgap and three-stage buffer extensions" loading="lazy">
  <figcaption><strong>Figure 1.</strong> Top-level LDO architecture showing the bias network, telescopic cascode error amplifier, PMOS pass device with OCP clamp loop, deep N-well feedback divider, and optional bandgap/buffer extensions.</figcaption>
</figure>

## Architecture and Circuit Fixes

The baseline schematic used a current-mirror bias network, a telescopic cascode error
amplifier, a PMOS pass transistor (`M19`, 240 μm / 0.5 μm), and a stacked
diode-connected NMOS feedback divider (`M20`/`M4`), without external feedback
resistors. Before sizing, I diagnosed and fixed five structural bugs in the starting
schematic while keeping the topology intact:

1. **Quiescent current blow-up:** Default sizing (`R0 = 1 kΩ`) burned ~3.9 mA in the
   bias branch alone. Re-sizing `R0` to `1.2 MΩ` and scaling mirror ratios cut
   no-load quiescent current to **23.0 μA** (spec ≤ 50 μA).
2. **Broken amplifier biasing:** Closed the floating PMOS active-mirror gate
   (`M17.G` to `M17.D`), tied the differential pair sources (`M2.S`/`M3.S`) into a
   proper tail node, and diode-connected `M15` (`0.5 μm / 15 μm`) to hold a stable
   ~1.45 V cascode bias across PVT.
3. **Eliminating feedback body-effect drift:** Moving `VOUT` to the pass-transistor
   drain (`M19.D`) and placing the upper feedback diode `M20` in an isolated **deep
   N-well NMOS** with its bulk tied to its source (`vfb`) matched `M20` and
   `M4` 1:1 with V<sub>SB</sub> = 0. That cancels first-order V<sub>TH</sub> and mobility drift,
   keeping `VOUT` within **±1 mV** across −55 °C to 125 °C (versus >±120 mV drift
   with a grounded-substrate NMOS).
4. **Over-current protection (OCP):** Added a single-dominant-pole OCP auxiliary loop
   that smoothly clamps hard-short current to **2.86 mA** steady-state (3.77 mA
   transient peak), keeping pass-transistor |V<sub>GS</sub>| at **1.30 V** instead of 4.42 V
   and recovering to 2.499 V in **0.843 ms** with zero overshoot once the short clears.

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/schematic-ldo-core.svg" alt="Transistor-level schematic of the 5V-to-2.5V LDO core circuit" loading="lazy">
  <figcaption><strong>Figure 2.</strong> Transistor-level schematic of the main LDO core (<code>ldo_core</code>): self-biased current reference (<code>R0 = 1.2 MΩ</code>), telescopic cascode error amplifier, PMOS pass transistor (<code>M19</code>), isolated deep N-well diode-connected feedback divider (<code>M20</code> with <code>B = S = vfb</code> matched 1:1 to <code>M4</code>), and output load (<code>CL = 1 μF, RESR = 1.6 Ω</code>).</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/schematic-ldo-ocp.svg" alt="Transistor-level schematic of the over-current and short-circuit protection auxiliary clamp loop" loading="lazy">
  <figcaption><strong>Figure 3.</strong> Over-current and short-circuit protection (OCP) auxiliary clamp loop (<code>ldo_ocp</code>): sense mirror <code>M_SNS</code> and single-pole RC filter (<code>R_SNS = 68 kΩ, C_SNS = 25 pF</code>) drive <code>M_N_OCP</code> and pull-up clamp <code>M_CLP</code> (<code>R_PU = 80 kΩ</code>) to restrict pass-device overdrive during hard shorts.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/spectre-ocp-recovery.png" alt="Spectre 18.1 OCP hard-short fault injection and automatic recovery transient" loading="lazy">
  <figcaption><strong>Figure 4.</strong> Over-current protection (OCP) transient under a 0.5 Ω hard short (40–120 μs): <code>vg_pass</code> clamps at 3.70 V to limit supply current, followed by a smooth 0.84 ms zero-overshoot recovery.</figcaption>
</figure>

## Physical Layout and Calibre Signoff

I built the full-custom layout of `ldo_core` in Virtuoso (`180.0 μm × 98.5 μm`,
**0.01773 mm²**) using standard PDK Pcells:

- A 32-segment serpentine high-resistance poly resistor for `R0` on the
  left, paired with a unified N-well PMOS block on the right.
- A 20-finger PMOS pass device (`12 μm × 20`) routed with combed M1 source feeds, a
  17 μm M2 power bus, and a 3–4 μm M3 output bus (electromigration checked at 2 mA:
  1.0 mV IR drop, 1.51 × 10<sup>5</sup> A/cm<sup>2</sup>).
- A closed `DNW + 4.5 μm NWELL` guard ring around `M20`, plus 252 vias and dense
  substrate/well ties across the cell.

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/virtuoso-layout.png" alt="Full-custom TSMC 0.18 um physical layout of ldo_core in Cadence Virtuoso" loading="lazy">
  <figcaption><strong>Figure 5.</strong> Full-custom layout of <code>ldo_core</code> (180.0 μm × 98.5 μm, 0.01773 mm²) showing the 32-segment high-resistance poly resistor (left), unified N-well PMOS block and 20-finger pass device (top right), and closed DNW guard ring around <code>M20</code> (middle right).</figcaption>
</figure>

All physical signoff checks ran cleanly in **Mentor Calibre v2019.3**:

| Signoff Step | Tool | Result |
|---|---|---|
| Schematic ERC | Virtuoso `schCheck` | **8/8 schematics clean** (0 errors, 0 warnings) |
| DRC | Mentor Calibre DRC | **0 violations** across 3,432 flat shapes |
| LVS | Mentor Calibre LVS | **CORRECT** (4/4 ports, 11/11 nets, 15/15 reduced devices) |
| Antenna | Mentor Calibre ANT | **0 violations** |
| Parasitic extraction | Mentor Calibre xRC (`-rc`) | Extracted **1,687 R + 551 C** across 51 MOS fingers + 32 resistor segments |

## Pre-Layout vs. Calibre xRC Post-Layout Results

Spectre 18.1 simulations at `TT, VDD = 5.0 V, 27 °C` with `CL = 1 μF, RESR = 1.6 Ω`:

| Metric | Target | Pre-Layout | Calibre xRC PEX |
|---|---|---|---|
| Output voltage (`1 mA`) | 2.50 V ± 50 mV | 2.49901 V | **2.49895 V** (−68 μV shift) |
| Quiescent current (`IOUT = 0`) | ≤ 50 μA | 23.03 μA | **23.02 μA** |
| Line regulation (`4.5–5.5 V`) | ≤ 1.0 mV/V | 0.603 mV/V | **0.607 mV/V** |
| Load regulation (`0.1–2.0 mA`) | ≤ 5.0 mV | 1.96 mV/mA | **2.06 mV/mA** (+0.1 Ω routing) |
| Dropout voltage (`1 / 2 mA`) | — | 41.8 / 82.8 mV | **46.3 / 91.7 mV** |
| Loop gain (`0.1 / 1 / 2 mA`) | ≥ 45 dB | 78.0 / 87.0 / 88.5 dB | **78.0 / 87.0 / 88.5 dB** |
| Phase margin (`0.1 / 1 / 2 mA`) | ≥ 60° | 93.8° / 89.5° / 83.6° | **94.2° / 90.1° / 84.3°** |
| PSRR (`1 kHz / 100 kHz / 1 MHz`) | ≥ 35 dB | 63.0 / 59.7 / 57.9 dB | **63.0 / 58.9 / 56.9 dB** |
| Load step (`0.1 ↔ 2 mA`, 100 ns) | Stable | 3.96 mV undershoot | **4.07 mV undershoot, 0 mV overshoot** |
| Integrated noise (`10 Hz–100 kHz`) | — | 51.67 μVrms | **51.44 μVrms** |

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/calibre-pex-verify.png" alt="Pre-layout versus Calibre xRC PEX post-layout comparison across loop stability, PSRR, load-step transient, and dropout" loading="lazy">
  <figcaption><strong>Figure 6.</strong> Pre-layout vs. Calibre xRC PEX post-layout verification (1,687 R + 551 C): (a) STB loop gain and phase, (b) PSRR across 10 Hz–10 MHz, (c) 0.1 ↔ 2.0 mA load-step transient, and (d) 2.0 mA dropout sweep.</figcaption>
</figure>

- **45-corner PVT sweep (`TT/FF/SS/FS/SF × −55/27/125 °C × 4.75/5.0/5.25 V`):** 100%
  pass; worst-case phase margin is **80.2°** (`SS, 125 °C`), worst PSRR is **58.9 dB**.
  Six extreme corners were also re-verified with the xRC PEX netlist (all pass).
- **1,000-run Spectre Monte Carlo:** `1000/1000` samples passed both `VOUT` and `IQ`
  specs (`VOUT`: μ = 2.4990 V, σ = 3.05 mV, C<sub>pk</sub> = 5.35; `IQ`: μ = 23.02 μA,
  σ = 0.51 μA).
- **Small-signal & noise analysis:** Measured stage-by-stage AC gain (A<sub>ota</sub> =
  46.73 dB, A<sub>pass</sub> = 46.27 dB, β = −6.02 dB)
  matched STB loop gain (`86.97 dB`) exactly, identifying impact-ionization substrate
  conductance in `M13` as the factor setting R<sub>ota,eff</sub> = 3.08 MΩ
  and placing f<sub>p2</sub> ≈ 105.4 kHz right next to the 99.5 kHz ESR zero.
  Even with a 10 mΩ ceramic cap, PEX phase margin stays at **53.1°** at 1 mA.

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/spectre-pvt-corners.png" alt="45-point PVT corner verification of output voltage, quiescent current, DC loop gain, and phase margin" loading="lazy">
  <figcaption><strong>Figure 7.</strong> 45-point PVT corner sweep (5 process corners × −55/27/125 °C × 4.75/5.0/5.25 V): output voltage stays tightly centered at 2.499 V, I<sub>Q</sub> remains well below 50 μA, DC gain exceeds 80 dB, and phase margin stays above 80° across every corner.</figcaption>
</figure>

## Front-End and Back-End Extensions

To round out the regulator into a self-contained reference-to-output chain, I also
built and simulated two companion blocks in Virtuoso:

- **Curvature-compensated bandgap reference (`1.250 V`):** Uses a PMOS-input two-stage
  op-amp, `1:8` BJT core, and second-order curvature compensation to reduce −55 °C to
  125 °C drift from 3.72 mV (`16.5 ppm/°C`, first-order) down to **0.223 mV**
  (**0.99 ppm/°C**, a 16.7× reduction).
- **Three-stage RNMC output buffer (`2.50 V`):** Telescopic input stage, non-inverting
  gain stage, and 360 μm/0.5 μm PMOS output stage with nested Miller compensation,
  reaching **121.0 dB** DC loop gain, **3.56 MHz** UGF, **104.0°** PM, and **56.3 μV**
  load regulation across `0.1–5.0 mA` (**11.5 mΩ** closed-loop output resistance).
- **Full cascaded chain (Bandgap → LDO → Buffer):** Running off `VDD = 5 V` with no
  ideal reference, the full chain holds `2.5005 V` with **0.56 mV** peak-to-peak drift
  from −55 °C to 125 °C.

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/schematic-bg-ref.svg" alt="Transistor-level schematic of the high-order curvature-compensated bandgap reference" loading="lazy">
  <figcaption><strong>Figure 8.</strong> Transistor-level schematic of the front-end curvature-compensated bandgap reference (<code>bg_ref_core</code>), combining a 1:8 PNP core (<code>Q1</code>/<code>Q2</code>), a PMOS-input two-stage op-amp, and second-order curvature compensation producing both first-order (<code>VREF_1ST</code>) and compensated (<code>VREF_HO</code>) outputs.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/spectre-bandgap-ho.png" alt="High-order curvature-compensated bandgap reference temperature drift and PSRR" loading="lazy">
  <figcaption><strong>Figure 9.</strong> Front-end curvature-compensated bandgap reference (Spectre 18.1): −55 °C to 125 °C drift drops from 3.72 mV (16.5 ppm/°C, first-order) to 0.22 mV (0.99 ppm/°C).</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/schematic-buffer-3stage.svg" alt="Transistor-level schematic of the three-stage RNMC unity-gain output buffer" loading="lazy">
  <figcaption><strong>Figure 10.</strong> Transistor-level schematic of the three-stage unity-gain output buffer (<code>buffer_3stage</code>) using reversed nested Miller compensation (RNMC) for 121.0 dB DC loop gain and 104.0° phase margin.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/tsmc18-ldo/spectre-fullsys-mc.png" alt="Full cascaded Bandgap-LDO-Buffer temperature sweep and 1000-run Monte Carlo mismatch histogram" loading="lazy">
  <figcaption><strong>Figure 11.</strong> Full cascaded system (Bandgap → LDO → 3-stage buffer) across −55 °C to 125 °C (left, 0.56 mV total drift) and 1,000-run Spectre Monte Carlo mismatch histogram (right, 100% pass, C<sub>pk</sub> = 5.35).</figcaption>
</figure>
