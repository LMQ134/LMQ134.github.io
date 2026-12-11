---
title: "Hitting the Routing Wall at 125 MHz: FPGA Timing Closure and Guardband Lessons"
date: 2026-10-31
weight: 1
description: "What pushing a five-stage MIPS core from 75 to 117 MHz taught me about logic depth vs. routing delay, why D-Cache and prefetch lost to timing, and why +0.107 ns WNS still failed on hardware."
tags: ["FPGA", "Timing Closure", "Computer Architecture", "MIPS", "EDA"]
---

When you start optimizing a processor on paper, it is easy to treat CPI and clock
frequency as separate dials. In practice, every microarchitectural feature you add
shows up in post-implementation timing, and on an FPGA you hit a routing wall much
sooner than textbook pipeline diagrams suggest.

Here are the three biggest lessons from pushing my five-stage MIPS core from an
initial **75 MHz** build up to **117 MHz**, and then trying (and stopping) at
**125 MHz**.

## 1. Cutting Logic Levels Only Takes You So Far

Under a 100 MHz constraint, my worst critical path sat at **9.65 ns**, dominated by
the instruction-fetch tag lookup and control fanout. The first few RTL fixes paid off
immediately:

- Moving I-Cache tag and valid arrays out of distributed RAM into flip-flops with 32
  parallel comparators per way took the 23-bit comparison completely off the
  index-dependent path, cutting fetch from **12–13 logic levels down to ~8**.
- Replicating a stall/control net driving **7,714 loads** via `max_fanout` recovered
  **0.718 ns** in a single round.
- Replacing duplicated equality checks in decode with a shared, mux-selected
  comparator pulled WNS from **−1.035 ns to −0.558 ns**.

<figure class="diagram-figure">
  <img src="/images/mips-processor/icache-hit-path.svg" alt="I-Cache parallel FF tag compare and 32:1 index mux" loading="lazy">
  <figcaption><strong>Figure 1.</strong> Pre-computing all 32 tag comparisons in parallel turns the index-dependent fetch critical path into a single 1-bit 32:1 mux.</figcaption>
</figure>

After three iterations targeting **125 MHz** (8.0 ns period), though, WNS stalled at
**−0.342 ns**. Opening the routed timing reports showed why: **69% to 83% of the
remaining delay was interconnect routing, not LUT logic.** Once logic depth is already
thin, squeezing another LUT level out of RTL barely moves the needle because placement
spread and wire congestion dominate.

Rather than fighting diminishing returns or mangling the RTL with brittle placement
hacks, I stepped the target to **117.65 MHz** (8.5 ns period), where the same RTL
closed deterministically with **+0.16 ns WNS** (+56% over the starting 75 MHz core).

<figure class="diagram-figure">
  <img src="/images/mips-processor/icache-critical-path.svg" alt="I-Cache critical path reduction and deterministic closure at 117.65 MHz" loading="lazy">
  <figcaption><strong>Figure 2.</strong> Logic-level trimming from 12–13 levels to ~8 levels hit a routing-dominated floor at 125 MHz, leading to clean closure at 117.65 MHz.</figcaption>
</figure>

## 2. Features That Look Great in Simulation Can Lose in Wall-Clock Time

Execution time is `instructions × CPI × clock period`. Two additions that looked
obvious on paper ended up being net losses once routed:

- **Early D-Cache:** Adding a combinational tag/hit path dragged WNS down to
  **−1.086 ns**. Meanwhile, memory traces of the CryptoNight kernel revealed almost
  purely random addresses with negligible cache reuse. Keeping the D-Cache would have
  slowed the clock across every benchmark just to miss on the hardest workload.
- **Sequential-read SRAM prefetch:** Address comparison and bypass logic landed
  directly on the critical path (**−1.134 ns WNS**), wiping out its cycle savings.
- **Hardware divider:** A 32-cycle restoring divider sped up modulo-heavy kernels by
  ~5×, yet cost **5.6% in maximum clock frequency**—a real tradeoff rather than a
  free win.

Dropping features after measuring their physical cost was just as important as adding
the ones that stayed (the DSP48 multiplier and the decoupled LSU).

## 3. Passing STA at +0.107 ns Does Not Guarantee Hardware Reliability

The most memorable bug of the project never appeared in simulation. One build closed
timing at **+0.107 ns WNS**, passed every simulation regression and CI check, and then
hung intermittently on the FPGA board.

Between off-chip asynchronous SRAM timing tolerances (widening the read window from
20 ns to 30 ns and holding addresses for 40 ns fixed load corruption), board power
noise, and synthesis quirks across module boundaries, barely clearing 0 ns WNS left
zero room for physical margin. For the competition build, I intentionally backed off
to **100 MHz with ≥1 ns of slack**, keeping the 117 MHz build purely as the
timing-closure exploration point.

## Why This Points Toward Physical-Aware EDA

Every iteration above took an hour-scale synthesis and place-and-route loop just to
learn that a clean-looking RTL change created a routing hotspot. Having fast,
ML-assisted predictors that can flag routing congestion and post-P&R timing cliffs
directly from RTL or early netlists—before burning a full implementation run—is a
problem I want to work on in graduate school. The open-source Verilog RTL, Vivado
timing scripts, and Python differential verification suite are available at
[github.com/LMQ134/mips-dual-issue-cpu](https://github.com/LMQ134/mips-dual-issue-cpu).
