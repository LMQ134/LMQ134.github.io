---
title: "KWT-1 Feed-Forward ASIC Accelerator on E203 RISC-V SoC"
date: 2026-11-14
weight: 1
description: "A 32-lane INT16 feed-forward neural network accelerator integrated with the Hummingbird E203 RISC-V SoC via a custom NICE DMA engine, synthesized in SMIC 40 nm."
summary: "Built a 32-lane INT16 linear-layer accelerator for the KWT-1 Transformer on the E203 RISC-V SoC (SMIC 40 nm). Replacing CPU MMIO with a custom NICE DMA engine gave a 3.43× speedup on the DTCM reference path (61,404 cycles/task, 2,443 task/s at 150 MHz) for +0.85% area, and a shared 512 KiB System Bus revision reached 628.4 task/s across all 12 layers."
tags: ["ASIC", "AI Accelerator", "SystemVerilog", "RISC-V", "SMIC 40nm", "Synopsys DC"]
---

**Core developer · Sep – Nov 2026 · SystemVerilog, C, Python, Synopsys VCS & Design Compiler, SMIC 40 nm**  
**2026 National College Students Embedded Chip & System Design Competition — Chip Design Track · [Code](https://github.com/LMQ134/KWT-1-ASIC-Accelerator)**

This project accelerates the first linear layer of the KWT-1 (Keyword Transformer)
feed-forward network inside the Hummingbird E203 RISC-V SoC. Each task computes a
full matrix multiply-accumulate with bias and requantization:

```text
Y[99, 256] = sat16(round_away((bias[256] + X[99, 64] × W[64, 256]) / 2^shift))
```

That comes out to **1,622,016 scalar INT16 MACs** (INT32 bias, exact integer
accumulation with no intermediate truncation) producing **25,344 INT16 outputs** per
layer across 12 real KWT-1 layers. Offline per-layer power-of-two quantization was
calibrated in Python and checked against 600 local validation audio clips, keeping
worst-layer NRMSE down to **0.019653%**.

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/soc-architecture.svg" alt="Top-level E203 RISC-V SoC and NICE32 accelerator architecture" loading="lazy">
  <figcaption><strong>Figure 1.</strong> Top-level integration of NICE32 with the Hummingbird E203 RISC-V SoC, 32-bit System Bus, 512 KiB shared SRAM target, 128 KiB internal SRAM, and 32-lane INT16 PE array.</figcaption>
</figure>

## Compute Core and On-Chip Memory

A straightforward 4-lane baseline took **830,016 core cycles** per task. From there,
I iterated on data reuse, parallelism, and single-port SRAM banking:

- **4-row tiling (`TILE_ROWS=4`):** Groups the 99 input rows into 25 tiles (24 tiles
  of 4 rows plus a 3-row tail). Each weight read is reused across four rows while
  each input activation broadcasts across output lanes, cutting core cycles to
  **418,522** in the 4-lane version and sharply reducing weight SRAM reads.
- **32-lane parallel datapath:** Scales out to 32 parallel INT16 multipliers and
  38-bit accumulators (wide enough to hold the worst-case 64-term sum plus INT32 bias
  without overflow), processing the 256 output columns in 8 groups of 32 lanes.
- **Banked single-port SRAMs:** Maps internal buffers onto **226 physical single-port
  SRAM macros** (`128 KiB` total: X, W, bias, and Y). Weight banks are interleaved by
  low address bits so compute reads take priority while incoming weights stream into
  idle banks, overlapping data movement with computation and bringing active core
  execution down to **52,680 cycles**.

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/compute-dataflow.svg" alt="32-lane INT16 PE array and 4-row tiling dataflow" loading="lazy">
  <figcaption><strong>Figure 2.</strong> Internal compute dataflow: each input activation broadcasts across 32 PEs while each 32-weight vector is reused over 4 consecutive rows using four 38-bit accumulators per PE.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/weight-groups.svg" alt="Weight matrix partitioning into 8 column groups W0 to W7 and corresponding output slices" loading="lazy">
  <figcaption><strong>Figure 3.</strong> Partitioning of the 64×256 weight matrix into eight 4 KiB column groups (W0–W7). Each group sweeps all 99 rows in 4-row tiles before advancing to the next group.</figcaption>
</figure>

A key architectural choice was stopping weight reuse at 4 rows rather than stretching
across all 99 rows. Extending reuse to 99 rows would shrink internal weight reads by
25×, but would bloat live partial sums from **608 B** (easily held in local
registers) to **~14.7 KiB** of SRAM read-modify-write traffic—while leaving external
cold weight loads completely unchanged.

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/reuse-tradeoff.svg" alt="Tradeoff comparison between 4-row interleaved reuse and full 99-row reuse" loading="lazy">
  <figcaption><strong>Figure 4.</strong> 4-row interleaved reuse vs. full 99-row reuse: keeping live partial sums in 608 B of local registers avoids 14.7 KiB of partial-sum SRAM RMW traffic.</figcaption>
</figure>

## Breaking the CPU MMIO Bottleneck with NICE DMA

Integrating the 32-lane core over CPU-driven MMIO exposed a textbook host-memory
bottleneck. Even after packing two INT16 elements per 32-bit word and separating code
and data across ITCM/DTCM, the E203 CPU still spent **210,766 cycles/task**
(`711.69 task/s` at 150 MHz), leaving the compute core stalled for 114,740 cycles
waiting on weights.

To eliminate CPU word-by-word transfer loops, I replaced the host MMIO path with a
custom **E203 NICE coprocessor DMA engine** (`nice32_top.sv`, `ffn_dma32.sv`). The
CPU configures the tensor base addresses and kicks off the task in 18 cycles; the
hardware engine then autonomously loads `X`, `bias`, and the first weight group,
launches the core, streams the remaining weight groups while compute runs, and writes
completed output tiles back in row-major order.

| Configuration (E203 RTL, 12 real layers) | Cycles / task | Throughput @ 150 MHz | Accelerator area |
|---|---:|---:|---:|
| 32-lane MMIO (DTCM reference) | 210,766 | 711.69 task/s | 1.152 mm² |
| **32-lane NICE DMA (DTCM reference)** | **61,404** | **2,442.84 task/s (3.43×)** | **1.162 mm² (+0.85%)** |
| Shared System Bus 512 KiB SRAM (v2, incl. cold load) | 274,603 | 546.24 task/s | — |
| **Shared System Bus 512 KiB SRAM (v3 controller opt.)** | **238,701** | **628.40 task/s (+15.0%)** | — |

On the DTCM reference path, NICE DMA cut total cycles by **3.43×** while adding less
than **0.85%** to accelerator area. All 12 KWT-1 layers passed bit-exact against the
integer reference model.

## Shared 512 KiB System Bus Revision

Mid-competition rule clarifications required task tensors to be loaded cold over the
E203 System Bus into a shared 512 KiB SRAM rather than pre-staged in DTCM, with full
initial-load cycles included in the timer.

Because the public E203 reference package left the `sysmem_icb` port as a stub, I
implemented a compliant 32-bit single-port 512 KiB shared SRAM target using **64
`RAMSP4096X16` macros** without modifying E203's CPU, LSU, BIU, or bus fabric (157
platform RTL files hash-verified untouched). Bus monitors reject any accelerator
access to ITCM/DTCM and verify all 11,616 input reads and 12,672 result writes per
task.

Running full 12-layer VCS regressions with cold initial loads timed end to end gave
**274,603 cycles/task** (`546.24 task/s` at 150 MHz: 104,553 load cycles + 170,050
NICE run cycles). A follow-up controller optimization cut 35,902 cycles down to
**238,701 cycles/task** (**628.40 task/s**, +15.0%).

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/task-schedule.svg" alt="Task execution pipeline and overlap across CPU load, DMA read, 32-lane PE compute, and DMA writeback" loading="lazy">
  <figcaption><strong>Figure 5.</strong> End-to-end task schedule on the shared-SRAM system: CPU cold-loads tensors first, then NICE32 overlaps weight streaming (W1–W7) and output writeback (Y) with 32-lane PE execution.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/kwt1-asic/memory-traffic.svg" alt="Two-level memory hierarchy and 35,904 bus transaction ledger across shared and internal SRAM" loading="lazy">
  <figcaption><strong>Figure 6.</strong> Two-level memory traffic ledger: every shared-SRAM transfer traverses E203's native 32-bit System Bus and ICB protocol (35,904 timed bus transactions, 143,616 B per task).</figcaption>
</figure>

## SMIC 40 nm Synthesis and Power

Synthesis and power estimation were run on the `nice32_top` accelerator hierarchy
(NICE interface, DMA, 32-lane compute core, and 226 internal SRAM macros) in **SMIC
40 nm RVT** (`SS 0.99 V / 125 °C`, Synopsys Design Compiler `T-2022.03-SP5-5`):

| Metric | Value | Scope / Notes |
|---|---|---|
| Accelerator area | **1.162 mm²** | 0.862 mm² SRAM macros + 0.300 mm² standard-cell logic |
| Target clock | **150 MHz** (6.67 ns) | Pre-layout STA closed (+0.19 ps setup, +0.32 ps hold; no false paths) |
| Dynamic + leakage power | **38.95 mW** | Gate-level SAIF on real task 0 (30.22 mW internal, 6.77 mW switching, 1.97 mW leakage) |
| Energy per task | **15.94 μJ/task** | Same 61,396-cycle gate-level task window |

Gate-level simulation of the synthesized netlist passed bit-exact on real task 0,
with 100% SAIF activity coverage across all nets, ports, and pins after auditing
static SRAM macro tie-offs (`EMA`, `EMAW`, `RET1N`). Two boundaries remain open work:
the 150 MHz timing closure is single-corner pre-layout with tight picosecond slack,
and whole-SoC power (including E203, TCMs, and the 512 KiB shared SRAM target) has
not yet been measured after the shared-bus revision.

## Verification

- **Bit-exact SoC regression:** All 12 KWT-1 layers (25,344 outputs each) verified
  zero-mismatch on VCS with real E203 RV32IMAC firmware and independent testbench
  memory checks.
- **Protocol and corner stress tests:** Random bus backpressure, mid-input and
  mid-output resets, error responses, back-to-back tasks, and extreme synthetic
  vectors.
- **Shared-SRAM unit tests:** Verified all 32 banks' boundary addresses, byte/zero
  write strobes, out-of-range and unaligned error handling, and post-reset reads.
