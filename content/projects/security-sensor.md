---
title: "FPGA-Based Digital Security Sensor"
date: 2026-08-15
weight: 2
description: "An FPGA security subsystem that monitors clock glitches and voltage/temperature drift, with startup self-calibration and a hardware response path."
summary: "2026 FMSH Cup national finalist entry. Combines ring-oscillator, delay-line, and pulse-width sensors with self-calibration, a watchdog, and hardware NMI/key-erasure outputs. Runs at 200 MHz using 1,382 LUTs, 2,006 FFs, and 0.223 W estimated power."
tags: ["Hardware Security", "FPGA", "Verilog", "CDC", "APB", "Timing"]
---

**Core developer · June – August 2026 · Zynq-class FPGA, Verilog, Vivado 2024.2**  
**2026 FMSH Cup — National College Students Electronic Design Invitational Contest,
Digital & FPGA track, national finalist**  
**Advisor: Prof. Guipeng Liu · [Code](https://github.com/LMQ134/fuweibei)**

Clock glitches or sudden shifts in supply voltage and temperature can push a chip into
fault states before software notices, or disrupt the CPU that's supposed to check for
them.

To handle that, we built a hardware monitoring subsystem that runs independently of
the CPU and triggers a response on its own. It spans four clock domains and brings
together environmental and glitch sensors, startup calibration, decision logic, an APB
configuration interface, and direct NMI/key-erasure outputs.

## Architecture

| Block | Role |
|---|---|
| APB configuration interface | Sets thresholds, enables, and debounce parameters; exposes status registers |
| Sensor array | Ring oscillator for voltage/temperature drift; delay-line and pulse-width detectors for clock glitches |
| Decision logic | Runs startup calibration, debouncing, watchdog checks, and multi-sensor fusion |
| Response logic | Raises NMI or asserts WIPE for hardware key erasure, latching both flags until reset |

The CPU configures thresholds and reads status over APB, while detection and fault
response stay on a dedicated hardware path.

## Catching Slow Drift and Short Glitches

Temperature and voltage shifts show up as frequency drift in a free-running oscillator.
We count a **51-stage LUT ring oscillator** (one LUT2 NAND and 50 LUT1 inverters) over
a **20 ms window** and compare it against a calibrated baseline. Counting over 20 ms
keeps quantization error below 0.5 ppm, well under our ±0.5% alarm threshold (actual
sensing accuracy also depends on routing and environmental noise).

Fast clock glitches need a different approach. A **16-stage LUT delay line** feeds a
tap pattern sampled at **200 MHz**; if the detector sees two or more transitions in a
single capture, it flags a glitch.

Alongside the delay line, a pulse-width monitor measures the monitored **15 MHz clock**
at **5 ns resolution** and trips whenever a pulse falls outside a **15–45 ns window**.
ORing both outputs lets each detector catch glitch shapes the other might miss.

## Calibration and Self-Monitoring

Because every FPGA board has slightly different process and routing characteristics,
the subsystem calibrates its own baseline right after power-up. It runs a coarse check
at 3× tolerance first, then a fine check at the configured threshold.

Once calibration finishes, the baseline is **frozen**. Continuously adapting it would
let a slow, deliberate voltage or temperature ramp ("boiling-frog" drift) blend into
the reference without tripping an alarm. Freezing it closes that loophole, though in a
long-running deployment you would also have to account for normal aging or ambient
drift.

A **100 ms watchdog** checks that sensor updates keep arriving; if a sensor stops
responding, the timeout triggers the erasure path rather than failing silently.

## Response Logic

A **1 ms startup blanking window** masks power-on and PLL-lock transients, and a
saturation counter requires an anomaly to hold for three consecutive windows on the
debounced path before firing.

Responses scale with fault severity. Temperature, voltage, or frequency drift raises an
**NMI (non-maskable interrupt)**, whereas a clock glitch, watchdog timeout, or combined
multi-sensor alarm asserts **WIPE** for hardware key erasure.

Both flags latch until hardware reset and cannot be cleared over APB by compromised
software. Keeping the entire path in hardware eliminates software response delay,
though confirming that key erasure finishes ahead of a specific attack would still
require measuring end-to-end delay under physical fault injection.

## Implementation and Verification

| Item | Result / Method |
|---|---|
| Logic resources | **1,382 LUTs / 2,006 FFs** |
| Estimated power | **0.223 W** (Vivado post-implementation estimate) |
| Clock frequency | **200 MHz** |
| Functional checks | Simulation testbench with false-positive and miss counters |
| Corner cases | Startup blanking, slow clock, and extreme glitches |
| Delay-line detector | Dedicated narrow-glitch testbench |
| Board testing | Signal-generator clock with XOR-injected glitches; VIO control/status; LEDs for NMI and WIPE |

The 0.223 W figure comes from Vivado's post-implementation power report rather than a
bench measurement, and the false-positive/miss counters were run in simulation rather
than full characterization across voltage and temperature corners.

## Takeaways

This project pushed my timing skills well beyond closing a single clock domain. Moving
events cleanly across four clock domains, sampling nanosecond-scale glitches, and
tuning calibration and debounce behavior all interacted in ways that only showed up
once the blocks were integrated.

It also drove home that security sensors always sit on a tradeoff between missed
detections and false alarms: cranking up sensitivity catches more faults, but makes
normal operating variation much more likely to trip the system.
