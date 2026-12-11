---
title: "When 32 MAC Lanes Sit Idle: Memory and Bus Bottlenecks in a RISC-V ASIC Accelerator"
date: 2026-11-14
weight: 2
description: "Lessons from integrating a 32-lane INT16 neural network accelerator into the E203 RISC-V SoC: why CPU MMIO starved the array, why 4-row reuse beat 99-row reuse, and what changed under a 512 KiB shared System Bus."
tags: ["ASIC", "AI Accelerator", "RISC-V", "Memory System", "SMIC 40nm"]
---

Building a fast multiply-accumulate array is rarely the hardest part of an AI
accelerator. Keeping it fed inside a real SoC with a narrow bus and single-port SRAMs
is where most of the actual performance is won or lost.

While designing the **KWT-1 / NICE32** feed-forward linear accelerator
(`X[99, 64] × W[64, 256] + bias`, 1.62M INT16 MACs per layer) for the Hummingbird
E203 RISC-V SoC in SMIC 40 nm, I ran head-first into three memory-system lessons that
shaped the entire architecture.

## 1. Adding More Compute Lanes Does Nothing When the Host Is Starving You

Scaling the compute core from a 4-lane baseline (`830,016` core cycles) to 4-row
tiling and **32 parallel INT16 lanes** backed by 226 banked single-port SRAM macros
cut active compute down to **52,680 cycles**.

Yet when I connected that 32-lane core to the E203 CPU over memory-mapped I/O (MMIO),
end-to-end execution took **210,766 cycles/task** (`711.69 task/s` at 150 MHz).
Profiling showed the core spent **114,740 cycles sitting idle waiting for weights**
because the CPU was stuck running software load/store loops word by word across the
ICB bus. Doubling the array to 64 lanes would have added area and power while barely
moving system throughput.

Replacing CPU MMIO with a small autonomous **E203 NICE coprocessor DMA engine**
eliminated the software transfer loop. The CPU sets tensor pointers and launches the
task in 18 cycles, and hardware streams weights while compute runs:

- End-to-end DTCM cycles dropped from **210,766 to 61,404** (**2,442.84 task/s**,
  **3.43× speedup**).
- Total accelerator area grew from **1.152 mm² to 1.162 mm²** (**+0.85%**).

Spending less than 1% area on autonomous data movement outperformed anything I could
have done inside the MAC array.

## 2. Cutting Internal Weight Reads 25× Does Not Mean 25× Speedup

Inside the compute core, each 32-weight vector is reused across **4 consecutive input
rows** (`TILE_ROWS=4`). An obvious question came up during design review: why stop at
4 rows instead of reusing each weight vector across all **99 rows**?

Comparing the two dataflows makes the hardware tradeoff clear:

| Dataflow | Internal W reads | Live partial sums | Storage requirement |
|---|---:|---:|---|
| **4-row interleaved reuse (chosen)** | 409,600 INT16 | 4 × 32 × 38 bit = **608 B** | Local flip-flop registers |
| Full 99-row reuse | 16,384 INT16 (25× fewer) | 99 × 32 × 38 bit ≈ **14.7 KiB** | Dedicated SRAM + RMW ports |

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/reuse-tradeoff.svg" alt="Comparison between 4-row interleaved reuse and full 99-row reuse" loading="lazy">
  <figcaption><strong>Figure 1.</strong> 4-row reuse keeps live partial sums inside 608 B of local registers; stretching to 99 rows forces ~14.7 KiB of partial-sum SRAM read-modify-write traffic without reducing external cold weight loads.</figcaption>
</figure>

Both designs execute the exact same 1,622,016 MACs and still pay the exact same
external weight transfer once per task. Trading 608 B of clean register accumulators
for 14.7 KiB of read-modify-write SRAM traffic would have hurt area, control
complexity, and 150 MHz timing closure without relieving the external bus.

## 3. System-Level Timing Boundaries Matter More Than Kernel Numbers

Halfway through the project, competition rules clarified that inputs and weights had
to be loaded cold over E203's native 32-bit System Bus into a **512 KiB shared SRAM**
inside the timed window, rather than pre-staged in DTCM.

Adding a compliant 64-macro shared SRAM target behind `sysmem_icb` (without touching
E203's CPU, LSU, or bus fabric) shifted the bottleneck immediately:

- **v2 shared-bus baseline:** **274,603 cycles/task** (`546.24 task/s` at 150 MHz),
  split into **104,553 cycles (38.07%)** for CPU cold loading and **170,050 cycles
  (61.93%)** for NICE execution.
- **v3 controller optimization:** Tightening handshakes and bus turnaround shaved
  35,902 cycles down to **238,701 cycles/task** (**628.40 task/s**, +15.0%).

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/task-schedule.svg" alt="Task schedule showing CPU cold load and overlapped NICE weight streaming, compute, and writeback" loading="lazy">
  <figcaption><strong>Figure 2.</strong> On the shared 512 KiB SRAM platform, cold data loading alone takes 38% of total task cycles before the accelerator even starts its overlapped compute/DMA phases.</figcaption>
</figure>

## Takeaway

Looking at the progression from 210k MMIO cycles → 61k DTCM NICE cycles → 238k
cold-loaded shared-bus cycles reinforced one rule for accelerator design: **never
evaluate a compute array in isolation from its memory hierarchy, bus protocol, and
loading boundary.** The open-source RTL and testbenches for this project are available
at [github.com/LMQ134/KWT-1-ASIC-Accelerator](https://github.com/LMQ134/KWT-1-ASIC-Accelerator).
