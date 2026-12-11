---
title: "CV"
layout: "cv"
description: "Mingquan Li's education, research interests, projects, awards, and technical skills."
---

## Research Interests

Computer architecture · AI and hardware accelerators · Digital & analog IC design ·
AI for design automation

## Education

<div class="cv-entry"><span class="when">2023 – present</span><span>
<strong>Lanzhou University</strong> — B.Eng. in Microelectronics Science and Engineering<br>
School of Physics · Project 985 university<br>
<strong>GPA 85/100</strong> · top 30% of the major
</span></div>

## Awards

<div class="cv-entry"><span class="when">2026</span><span>
<strong>Lanzhou University Outstanding Student Scholarship</strong><br>
Second Class, university level
</span></div>

<div class="cv-entry"><span class="when">Aug 2026</span><span>
<strong>National College Student Computer System Capability Competition</strong><br>
CPU Design Competition — National Excellence Award
</span></div>

<div class="cv-entry"><span class="when">Aug 2026</span><span>
<strong>"FMSH Cup" National College Students Electronic Design Invitational Contest</strong><br>
National Third Prize
</span></div>

## Projects

### KWT-1 Feed-Forward ASIC Accelerator on E203 RISC-V SoC
*Core developer · Sep – Nov 2026 · SystemVerilog, C, Python, Synopsys VCS & Design Compiler, SMIC 40 nm*  
*2026 National College Students Embedded Chip & System Design Competition — Chip Design Track · [Code](https://github.com/LMQ134/KWT-1-ASIC-Accelerator)*

Designed a 32-lane INT16 linear-layer accelerator (`X[99,64] × W[64,256] + bias`,
1.62M MACs/task) for the KWT-1 Transformer and integrated it into the Hummingbird
E203 RISC-V SoC.

- **Compute & memory architecture:** Evolved from a 4-lane baseline (830,016 core
  cycles) to 4-row tiling (`TILE_ROWS=4`) and 32 parallel INT16 MAC lanes backed by
  226 banked single-port SRAM macros (`128 KiB`), overlapping weight streaming with
  compute (52,680 active core cycles; worst-layer quantization NRMSE **0.019653%**
  across 600 validation audio clips).
- **NICE coprocessor DMA:** Replaced CPU word-by-word MMIO (210,766 cycles/task,
  711.7 task/s) with an autonomous E203 NICE DMA engine, cutting DTCM end-to-end
  execution to **61,404 cycles/task** (**2,442.8 task/s** at 150 MHz, **3.43×
  speedup**) for only **+0.85% area**, verified bit-exact across all 12 layers.
- **Shared System Bus revision:** Built a compliant 512 KiB shared single-port SRAM
  target (64 `RAMSP4096X16` macros) behind `sysmem_icb` without modifying E203's
  CPU/bus fabric; passed all 12 layers end-to-end with cold initial load at 274,603
  cycles/task (546.2 task/s), then tuned the controller down to **238,701
  cycles/task** (**628.4 task/s**, +15.0%).
- **SMIC 40 nm PPA:** Closed pre-layout timing at **150 MHz** (`SS 0.99 V / 125 °C`)
  for `nice32_top` at **1.162 mm²** (0.862 mm² SRAM + 0.300 mm² logic) and **38.95 mW**
  / **15.94 μJ/task** gate-level SAIF power (accelerator + internal SRAM; whole-SoC
  power not yet measured).

[Project details]({{< relref "/projects/kwt1-asic-accelerator" >}})

### 32-bit MIPS Processor
*Sole developer · Mar – Oct 2026 · Verilog, Vivado · [Code](https://github.com/LMQ134/mips-dual-issue-cpu)*

Built a five-stage pipelined processor supporting 47 MIPS instructions, precise
exceptions, and interrupts, along with hazard handling, CP0, a two-way set-associative
I-Cache, and UART peripherals in a minimal SoC.

- **Non-blocking memory path:** Redesigned the load-store unit to overlap pending SRAM
  reads with independent instructions, adding a 32-bit register-busy scoreboard, a
  two-entry request queue, a response FIFO, and store-to-load forwarding. Cut streaming
  copy from ~9.1 to **6–7 cycles/word** and matrix compute from 15.4 to **9–10 cycles/MAC**
  (the CryptoNight kernel saw no gain due to back-to-back data dependencies).
- **Datapath:** Replaced a multi-cycle multiplier FSM with a single-cycle DSP-mapped
  multiplier and added load-to-store forwarding. Implemented a 32-cycle hardware divider
  that gave ~5× speedup on modulo-heavy code at the cost of 5.6% clock frequency.
- **Timing closure:** Reworked I-Cache lookup and stall logic, shared branch
  comparators, and replicated high-fanout nets to raise the clock from **75 to 117 MHz
  (+56%)** with **+0.16 ns WNS** and **1.16 CPI**. Used a separate **100 MHz** build
  with ≥1 ns slack for competition hardware after a +0.107 ns WNS build showed
  intermittent board hangs.
- **Tradeoff analysis:** Evaluated and dropped both a D-Cache and sequential SRAM
  prefetch because their timing penalties (−1.09 ns and −1.13 ns WNS) outweighed any
  benefit on traces with near-random access patterns.

*Superscalar extension · Oct 2026*

- Added a rename table, free list, and **48-entry physical register file** to support
  in-order issue with out-of-order completion.
- Implemented **two-wide in-order issue** using a four-entry fetch queue with dynamic
  pairing (slot 0 handles the full ISA; slot 1 runs independent ALU ops), then added a
  load fast path and an eight-entry direct-mapped BTB after profiling load stalls and
  fetch bubbles.
- Compared against single-issue mode on the same RTL (on a separate dual-issue
  testbench), cut streaming copy from **8.54 to 5.64 cycles/word (−33.9%)** and 16×16
  matrix multiplication from **17.22 to 13.03 cycles/MAC (−24.3%)**.
- Wrote a Python ISA reference model, random program generator, and differential
  checker; passed 10 random seeds in two-wide mode and 6 in single-issue mode plus
  directed benchmarks and SoC boot tests, catching **21 RTL bugs and 5 testbench bugs**.

[Project details]({{< relref "/projects/mips-processor" >}})

### 5V-to-2.5V Precision LDO Regulator in TSMC 0.18 μm CMOS
*Sole developer · Oct – Dec 2026 · Cadence Virtuoso, Spectre 18.1, Mentor Calibre, TSMC 0.18 μm*  
*Undergraduate Thesis, Lanzhou University*

Completed schematic design, analytical modeling, full-custom layout, and post-layout
Calibre xRC PEX signoff for a 5V-to-2.5V LDO regulator using 3.3 V I/O devices
(`tsmc18rf`).

- **Circuit & drift cancellation:** Fixed five baseline schematic flaws and matched
  the stacked diode feedback divider using a deep N-well upper NMOS (`nmos3vdnw`,
  bulk tied to source) to cancel body-effect drift, holding `VOUT` within **±1 mV**
  across 45 PVT corners (`−55` to `125 °C`, `4.75–5.25 V`). Added a single-dominant-pole
  OCP loop clamping short-circuit current to **2.86 mA** with clean **0.843 ms**
  zero-overshoot recovery.
- **Full-custom layout & signoff:** Built a **180.0 μm × 98.5 μm (0.01773 mm²)**
  layout with a 20-finger pass transistor, 32-segment `rphripoly` resistor, and closed
  `DNW + NWELL` guard ring; passed **Calibre DRC (0 violations)**, **LVS (CORRECT)**,
  and **Antenna (0 violations)** cleanly.
- **Post-layout xRC PEX & Monte Carlo:** Extracted 1,687 R and 551 C; post-layout TT
  achieves **2.49895 V** (`−68 μV` shift), **23.02 μA** I<sub>Q</sub>, **0.607 mV/V** line
  regulation, **91.7 mV** dropout at 2 mA, **87.0 dB** loop gain, **90.1°** PM, and
  **63.0 dB** PSRR at 1 kHz. Passed **1,000/1,000** Monte Carlo runs (`VOUT` σ =
  3.05 mV, C<sub>pk</sub> = 5.35).
- **System extensions:** Designed a **0.99 ppm/°C** curvature-compensated bandgap
  reference (`1.250 V`, 16.7× lower drift than first-order) and a **121.0 dB**
  three-stage RNMC output buffer (`11.5 mΩ` output impedance across `0.1–5 mA`); full
  cascaded chain holds `2.5005 V` with **0.56 mV** drift over `−55` to `125 °C`.

[Project details]({{< relref "/projects/tsmc18-ldo-regulator" >}})

### FPGA-Based Digital Security Sensor
*Core developer · Jun – Aug 2026 · FPGA, Verilog, APB, clock-domain crossing*  
*2026 FMSH Cup — Digital & FPGA track, national finalist · Advisor: Prof. Guipeng Liu ·
[Code](https://github.com/LMQ134/fuweibei)*

Built a hardware fault-detection subsystem spanning four clock domains that raises an
NMI or triggers key erasure directly in hardware without waiting for the CPU.

- Combined a 51-stage LUT ring oscillator for temperature/voltage drift, a 16-stage
  LUT delay line for narrow clock glitches, and a 5 ns pulse-width monitor.
- Added startup self-calibration with a frozen baseline, a 100 ms watchdog, and
  reset-cleared NMI/WIPE flags that software cannot clear.
- Integrated sensing, decision logic, and an APB configuration interface; runs at
  **200 MHz** using **1,382 LUTs** and **2,006 FFs** (**0.223 W** Vivado estimate).
- Verified startup blanking, slow-clock faults, and narrow glitches in simulation
  with false-positive and miss counters, plus an on-board glitch-injection testbed.

[Project details]({{< relref "/projects/security-sensor" >}})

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

## Test Scores

<div class="cv-entry"><span class="when">IELTS</span><span>6.5</span></div>

---

<small>Last updated: December 2026</small>
