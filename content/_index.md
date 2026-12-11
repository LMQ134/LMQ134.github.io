I am an undergraduate studying **Microelectronics Science and Engineering** in the
School of Physics at [Lanzhou University](https://www.lzu.edu.cn/). My research
interests are **computer architecture, AI accelerators, and digital IC design**.

Most of my hands-on work has been in RTL design and FPGA implementation. I built a
five-stage MIPS processor from scratch and pushed its clock frequency from 75 MHz to
117 MHz by reworking the pipeline, memory path, and critical timing paths, then
extended it with register renaming and two-wide in-order issue. I also co-developed
an FPGA security sensor that catches clock glitches and voltage/temperature drift
across four clock domains and triggers a hardware response without waiting on the CPU.

Working through these projects made me curious about the gap between clean
architecture diagrams and what actually happens after synthesis and place-and-route.
Seeing routing congestion, memory latency, and resource limits reshape a design is
what I want to study in graduate school, including how ML-assisted EDA can predict
those bottlenecks earlier in the flow.

## Research Interests

- **Computer Architecture** — processor pipelines, memory systems, and hiding memory
  latency behind independent work.
- **AI & Hardware Accelerators** — dataflow mapping, on-chip buffering, and balancing
  compute against memory bandwidth.
- **Digital IC Design** — RTL design, timing closure, clock-domain crossing, and
  low-power implementation.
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

- **Mar – Oct 2026 — 32-bit MIPS Processor**  
  Built a five-stage pipelined processor supporting 47 MIPS instructions, precise
  exceptions, and interrupts, packaged with an I-Cache, CP0, and UART in a minimal
  SoC. Pushed the clock from **75 to 117 MHz (+56%)** and redesigned the load-store
  unit so independent instructions keep running while SRAM loads are in flight. Later
  added register renaming and two-wide in-order issue; compared against single-issue
  mode on the same RTL, dual-issue cuts cycles per word by **33.9% on streaming copy**
  and cycles per MAC by **24.3% on 16×16 matrix multiplication**.
  [Details]({{< relref "/projects/mips-processor" >}})

- **2026 — FPGA-Based Digital Security Sensor**  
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
Verilog · C · Python · Tcl
</span></div>

<div class="cv-entry"><span class="when">Hardware</span><span>
FPGA development · Xilinx Vivado (synthesis, implementation, timing closure, ILA debug) ·
clock-domain crossing · APB
</span></div>

<div class="cv-entry"><span class="when">Automation</span><span>
Tcl and Python scripts for project setup, implementation, bitstream generation,
timing-report parsing, and HDL linting · Git · Make
</span></div>

---

I am applying to **Fall 2027 Ph.D. programs** in computer architecture, AI accelerators,
and digital IC design. Feel free to reach out by email.
