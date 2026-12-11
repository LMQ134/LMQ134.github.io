I am an undergraduate studying **Microelectronics Science and Engineering** in the
School of Physics at [Lanzhou University](https://www.lzu.edu.cn/). My work sits at
the intersection of **computer architecture, AI accelerators, and physical-aware IC
design**.

Across four hardware projects—spanning RTL/FPGA microarchitecture, SMIC 40 nm ASIC
synthesis, and TSMC 0.18 μm full-custom layout—I kept running into the same theme:
**clean architecture diagrams routinely break down once physical reality enters the
loop.** On FPGA, pushing a MIPS core toward 125 MHz hit a 69–83% routing-delay wall
and showed that barely clearing 0 ns WNS still fails on real hardware. On ASIC, a
32-lane INT16 neural network accelerator sat idle for over 114,000 cycles until I
replaced CPU MMIO with an autonomous NICE DMA engine. On full-custom CMOS,
post-layout parasitics, substrate conductance, and short-circuit gate stress mattered
just as much as the textbook small-signal model.

In graduate school, I want to study how architectural decisions and physical
implementation interact—both by designing memory-aware accelerator and processor
microarchitectures, and by using ML-assisted EDA to predict routing, timing, and PPA
bottlenecks much earlier in the flow.

## Research Focus

- **Memory-Aware Architecture & AI Accelerators** — co-designing compute datapaths,
  on-chip SRAM banking, non-blocking load-store units, and DMA/bus interfaces so
  parallel hardware is not starved by memory latency or bandwidth.
- **Physical-Aware IC Design & ML-Assisted EDA** — modeling how RTL and circuit
  choices map to post-implementation timing, routing congestion, and layout
  parasitics, and exploring learned predictors that flag physical bottlenecks before
  full place-and-route.

**Questions I want to explore in my Ph.D.:**
1. How much off-chip memory latency can lightweight scheduling and autonomous data
   movement hide before scheduling hardware itself hits a timing or area wall?
2. Can RTL- and netlist-level representations predict routing-dominated timing cliffs
   and post-layout degradation accurately enough to guide architectural pruning early?

## Education

<div class="cv-entry"><span class="when">2023 – present</span><span>
<strong>Lanzhou University</strong> — B.Eng. in Microelectronics Science and Engineering<br>
School of Physics · Project 985 university<br>
<strong>GPA 85/100</strong> · top 30% of the major
</span></div>

## Honors & Awards

- **2026** — Lanzhou University Outstanding Student Scholarship, Second Class
- **Aug 2026** — National College Student Computer System Capability Competition,
  CPU Design Competition: National Excellence Award
- **Aug 2026** — "FMSH Cup" National College Students Electronic Design Invitational
  Contest: National Third Prize

## Selected Projects

- **Sep – Nov 2026 — KWT-1 Feed-Forward ASIC Accelerator on E203 RISC-V SoC**  
  Designed a 32-lane INT16 linear-layer accelerator (`X[99,64] × W[64,256] + bias`)
  with 4-row tiling and 226 banked single-port SRAM macros, integrated into the
  Hummingbird E203 SoC in **SMIC 40 nm**. Replacing CPU MMIO with a custom NICE
  coprocessor DMA engine gave a **3.43× speedup** on the DTCM path (**61,404
  cycles/task**, **2,443 task/s** at 150 MHz) for **+0.85% area** (**1.162 mm²**,
  **38.95 mW** accelerator power, **15.94 μJ/task**). Also built a compliant 512 KiB
  shared System Bus SRAM revision verified bit-exact across all 12 layers (**628.4
  task/s** with cold initial load).
  [Details]({{< relref "/projects/kwt1-asic-accelerator" >}}) ·
  [Code](https://github.com/LMQ134/KWT-1-ASIC-Accelerator)

- **Mar – Oct 2026 — 32-bit MIPS Processor**  
  Built a five-stage pipelined processor supporting 47 MIPS instructions, precise
  exceptions, and interrupts, packaged with an I-Cache, CP0, and UART in a minimal
  SoC. Pushed the clock from **75 to 117 MHz (+56%)** and redesigned the load-store
  unit so independent instructions keep running while SRAM loads are in flight. Later
  added register renaming and two-wide in-order issue; compared against single-issue
  mode on the same RTL, dual-issue cuts cycles per word by **33.9% on streaming copy**
  and cycles per MAC by **24.3% on 16×16 matrix multiplication**.
  [Details]({{< relref "/projects/mips-processor" >}}) ·
  [Code](https://github.com/LMQ134/mips-dual-issue-cpu)

- **Oct – Dec 2026 — 5V-to-2.5V Precision LDO Regulator in TSMC 0.18 μm CMOS**  
  Undergraduate thesis covering circuit debugging, sizing, full-custom layout
  (**0.0177 mm²**), and **Mentor Calibre DRC/LVS/Antenna/xRC PEX** signoff in
  Cadence Virtuoso and Spectre 18.1. Deep N-well feedback matching keeps `VOUT`
  within **±1 mV** across 45 PVT corners (`−55` to `125 °C`), with **23.0 μA**
  quiescent current, **87.0 dB** loop gain, **90.1°** phase margin, **63.0 dB** PSRR,
  and 100% pass across 1,000 Monte Carlo runs (C<sub>pk</sub> = 5.35). Also built a
  **0.99 ppm/°C** curvature-compensated bandgap reference and a **121 dB** three-stage
  RNMC output buffer.
  [Details]({{< relref "/projects/tsmc18-ldo-regulator" >}})

- **Jun – Aug 2026 — FPGA-Based Digital Security Sensor**  
  Built a hardware monitor that detects clock glitches and temperature or voltage
  drift across four clock domains, combining a ring oscillator, delay-line and
  pulse-width detectors, startup self-calibration, and a watchdog. On a fault, the
  hardware path raises an NMI or triggers key erasure directly without waiting for
  software. Runs at **200 MHz** using **1,382 LUTs** and **2,006 FFs** (**0.223 W**
  Vivado estimate).
  [Details]({{< relref "/projects/security-sensor" >}}) ·
  [Code](https://github.com/LMQ134/fuweibei)

## Skills

<div class="cv-entry"><span class="when">Languages</span><span>
SystemVerilog · Verilog · C · Python · Tcl
</span></div>

<div class="cv-entry"><span class="when">Digital & ASIC</span><span>
Xilinx Vivado (FPGA synthesis, timing closure, ILA debug) · Synopsys VCS & Design
Compiler (SMIC 40 nm) · RISC-V E203 (NICE / ICB) · APB · clock-domain crossing
</span></div>

<div class="cv-entry"><span class="when">Analog & Signoff</span><span>
Cadence Virtuoso & Spectre (TSMC 0.18 μm) · Mentor Calibre (DRC, LVS, Antenna, xRC
PEX) · PVT & Monte Carlo verification
</span></div>

<div class="cv-entry"><span class="when">Automation</span><span>
Python and Tcl scripts for EDA flows, timing/PPA parsing, differential verification,
and HDL linting · Git · Make
</span></div>

---

I am applying to **Fall 2027 Ph.D. programs** in computer architecture, AI accelerators,
and IC design / EDA. Feel free to reach out by email.
