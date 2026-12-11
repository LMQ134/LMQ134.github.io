I am an undergraduate studying **Microelectronics Science and Engineering** in the
School of Physics at [Lanzhou University](https://www.lzu.edu.cn/). My research
interests are **computer architecture, AI accelerators, and IC design**.

My hands-on work spans RTL/FPGA design, ASIC front-end synthesis, and full-custom
transistor-level layout. I built a 32-lane INT16 feed-forward neural network
accelerator for the E203 RISC-V SoC in SMIC 40 nm, designed a five-stage MIPS
processor on FPGA and extended it to two-wide issue, completed a full-custom
5V-to-2.5V LDO regulator in TSMC 0.18 μm through Calibre DRC/LVS/xRC PEX signoff,
and co-developed an FPGA fault-detection security sensor.

Working across these layers made me curious about the gap between clean architecture
diagrams and what actually happens after synthesis, place-and-route, and parasitic
extraction. Seeing routing congestion, memory bandwidth, and physical constraints
reshape a design is what I want to study in graduate school, including how
ML-assisted EDA can predict those bottlenecks earlier in the flow.

## Research Interests

- **Computer Architecture** — processor pipelines, memory systems, and hiding memory
  latency behind independent work.
- **AI & Hardware Accelerators** — dataflow mapping, on-chip buffering, and balancing
  compute against memory bandwidth.
- **Digital & Analog IC Design** — RTL design, timing closure, clock-domain crossing,
  and full-custom transistor-level layout and verification.
- **AI for Design Automation** — circuit representation learning and early prediction
  of timing, area, and routing quality before place-and-route.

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

- **Oct – Nov 2026 — KWT-1 Feed-Forward ASIC Accelerator on E203 RISC-V SoC**  
  Designed a 32-lane INT16 linear-layer accelerator (`X[99,64] × W[64,256] + bias`)
  with 4-row tiling and 226 banked single-port SRAM macros, integrated into the
  Hummingbird E203 SoC in **SMIC 40 nm**. Replacing CPU MMIO with a custom NICE
  coprocessor DMA engine gave a **3.43× speedup** on the DTCM path (**61,404
  cycles/task**, **2,443 task/s** at 150 MHz) for **+0.85% area** (**1.162 mm²**,
  **38.95 mW** accelerator power, **15.94 μJ/task**). Also built a compliant 512 KiB
  shared System Bus SRAM revision verified bit-exact across all 12 layers (**628.4
  task/s** with cold initial load).
  [Details]({{< relref "/projects/kwt1-asic-accelerator" >}})

- **Mar – Oct 2026 — 32-bit MIPS Processor**  
  Built a five-stage pipelined processor supporting 47 MIPS instructions, precise
  exceptions, and interrupts, packaged with an I-Cache, CP0, and UART in a minimal
  SoC. Pushed the clock from **75 to 117 MHz (+56%)** and redesigned the load-store
  unit so independent instructions keep running while SRAM loads are in flight. Later
  added register renaming and two-wide in-order issue; compared against single-issue
  mode on the same RTL, dual-issue cuts cycles per word by **33.9% on streaming copy**
  and cycles per MAC by **24.3% on 16×16 matrix multiplication**.
  [Details]({{< relref "/projects/mips-processor" >}})

- **Nov – Dec 2026 — 5V-to-2.5V Precision LDO Regulator in TSMC 0.18 μm CMOS**  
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
and IC design. Feel free to reach out by email.
