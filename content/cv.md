---
title: "CV"
layout: "cv"
description: "Mingquan Li's education, research interests, projects, awards, and technical skills."
---

## Research Interests

Computer architecture · AI and hardware accelerators · Digital IC design ·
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

### 32-bit MIPS Processor
*Sole developer · Mar – Oct 2026 · Verilog, Vivado*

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
Verilog · C · Python · Tcl
</span></div>

<div class="cv-entry"><span class="when">Hardware & Tools</span><span>
FPGA development · Xilinx Vivado (synthesis, implementation, timing closure, ILA debug) ·
clock-domain crossing · APB
</span></div>

<div class="cv-entry"><span class="when">Automation</span><span>
Tcl and Python scripts for EDA workflows and timing-report parsing · Git · Make
</span></div>

## Test Scores

<div class="cv-entry"><span class="when">IELTS</span><span>6.5</span></div>

---

<small>Last updated: December 2026</small>
