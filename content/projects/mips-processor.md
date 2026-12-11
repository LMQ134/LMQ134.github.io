---
title: "32-bit MIPS Processor: Design and Optimization"
date: 2026-10-31
weight: 2
description: "Design and FPGA implementation of a five-stage MIPS processor, covering memory-system optimization, timing closure, and a two-wide issue extension."
summary: "A five-stage MIPS SoC supporting 47 instructions. Pushed clock frequency from 75 to 117 MHz, redesigned the load-store unit, and later added register renaming and two-wide in-order issue. Dual-issue cuts cycles by 33.9% on streaming copy and 24.3% on 16×16 matrix multiplication compared with single-issue mode on the same RTL."
tags: ["MIPS", "Verilog", "Computer Architecture", "Superscalar", "FPGA", "Timing"]
---

**Sole developer · Mar – Oct 2026 · Verilog, Vivado**  
**National College Student Computer System Capability Competition — CPU Design
Competition, National Excellence Award · [Code](https://github.com/LMQ134/mips-dual-issue-cpu)**

I built a 32-bit five-stage pipelined processor supporting 47 MIPS instructions,
precise exceptions, and interrupts, along with hazard handling, CP0, a two-way
set-associative I-Cache, and UART peripherals in a minimal SoC.

Once the baseline core booted and passed tests, the rest of the work came down to two
competing goals: cutting cycle counts on benchmarks and raising the clock frequency.
Those two often pulled against each other, since an optimization that saved cycles
could easily stretch a critical path. Every change had to prove itself in both
simulation and post-implementation timing on the FPGA.

<figure class="diagram-figure">
  <img src="/images/mips-processor/overall-architecture.png" alt="Overall architecture of the extended two-wide MIPS processor with decoupled LSU and shared physical register file" loading="lazy">
  <figcaption><strong>Figure 1.</strong> Overall processor architecture (extended core): dual-fetch frontend with 8-entry BTB, 4-entry fetch queue, 32-entry RAT and 48-bit free bitmap, two-wide backend (Lane 0 full ISA + Lane 1 simple ALU), 48×32-bit shared PRF, and decoupled LSU/memory subsystem.</figcaption>
</figure>

## Datapath and Memory Improvements

**Single-cycle multiplication.** My first multiplier used a three-state FSM that
stalled the pipeline for two to three cycles on every multiply. Mapping a 32×32
multiplier directly onto DSP blocks (`(* use_dsp = "yes" *)`) eliminated that stall
and saved roughly two cycles per multiply in the matrix and crypto benchmarks.

<figure class="diagram-figure">
  <img src="/images/mips-processor/multiply-pipeline.png" alt="Comparison between blocking multiplier FSM and registered DSP48 multiply datapath" loading="lazy">
  <figcaption><strong>Figure 2.</strong> Replacing the blocking multi-cycle MDU state machine with a registered DSP48 multiply datapath and M-stage forwarding.</figcaption>
</figure>

**Load-to-store forwarding.** When a store immediately follows a word load and writes
the loaded value back out, the store grabs data straight from the M-stage memory
output, removing a two-cycle load-use stall. Byte and halfword loads still go through
their normal sign/zero-extension path.

**Write buffering.** A one-entry write buffer lets an accepted store leave the pipeline
while the SRAM transaction finishes in the background. Younger memory requests stall
until it drains to preserve read-after-write order. In the later load-store-unit
redesign, a store queue took over this role.

**Hardware division.** I added a 32-cycle restoring divider for division and remainder
instructions. It gave roughly a **5× speedup on modulo-heavy benchmarks**, though it
cost **5.6% in achievable clock frequency**, so whether it's worth enabling depends on
how division-heavy the workload is.

**Instruction cache.** The I-Cache is 32 sets, two ways, with 128-bit lines, LRU
replacement, a single-line bypass buffer, prefetching, and a stalled-instruction
buffer. Indexing tag reads from a registered address keeps `next_pc` off the cache
lookup critical path.

<figure class="diagram-figure">
  <img src="/images/mips-processor/icache-refill.png" alt="I-Cache fetch hit path and SRAM refill bypass register" loading="lazy">
  <figcaption><strong>Figure 3.</strong> I-Cache hit and refill paths: current-PC parallel FF tag checks run alongside next-PC instruction RAM reads, while the refill bypass register forwards returning miss words without an extra cycle of wait.</figcaption>
</figure>

## Overlapping Loads with Independent Instructions

The off-chip asynchronous SRAM takes three cycles to read. In the original pipeline,
any load sitting in the M stage froze the whole core, even when the following
instructions didn't need its result.

I redesigned the load-store unit so a load can send off its request and leave the
pipeline before data comes back, letting independent instructions keep executing until
decode hits a true dependency or another structural hazard.

Four pieces make this work:

- A **register-busy scoreboard** marks a load's destination register on issue
  and clears it once writeback completes (32-bit in the single-issue core, expanded
  to 48 physical registers in the renamed core).
- The **hazard unit** stalls in decode whenever an instruction reads a busy register.
  Because issue is still in order, younger instructions wait behind it.
- A **request queue** feeds the SRAM controller back-to-back requests without
  inserting a handshake bubble between transactions.
- A **response FIFO** carries `{valid, rd, rdata}` straight to a register-file write
  port, while a store queue snoops incoming load addresses and forwards matching
  pending store data.

<figure class="diagram-figure">
  <img src="/images/mips-processor/decoupled-lsu.png" alt="Decoupled load-store unit architecture with load/store queues, busy scoreboard, and response tags" loading="lazy">
  <figcaption><strong>Figure 4.</strong> Decoupled LSU subsystem (shown in the extended 48-PRF configuration): load and store queues decouple SRAM latency from the pipeline, while response tags wake up waiting dependents and clear scoreboard bits on writeback.</figcaption>
</figure>

Letting loads finish out of order with the rest of the pipeline introduced a couple of
corner cases. To prevent write-after-write bugs, a younger instruction targeting a
busy register has to wait before writeback so an older load can't clobber its result.
Exception and syscall redirects also drain pending loads first to keep state precise.

Here is how the benchmarks moved after this redesign:

| Benchmark | Before | After |
|---|---|---|
| MATRIX — two reads and a MAC per inner iteration | 15.4 cycles/MAC | **9–10 cycles/MAC** |
| STREAM — streaming load-store loop | 9.1 cycles/word | **~6–7 cycles/word** |
| CryptoNight kernel | ~26 cycles/round | **Unchanged** |

In the CryptoNight loop, instructions depended on each load almost immediately, leaving
almost no independent work to hide the SRAM latency. That's why the same change helped
MATRIX and STREAM significantly while leaving CryptoNight flat.

## Timing Closure

Under a 100 MHz constraint, the worst path started at 9.65 ns. Aiming for 125 MHz
meant cutting delay down to an 8 ns clock period.

| Change | Effect |
|---|---|
| Flip-flop I-Cache tag/valid arrays and parallel comparators | Cut fetch path from 12–13 logic levels to ~8 |
| Replicating a net driving 7,714 loads via `max_fanout` | Saved 0.718 ns in the first round |
| Simplifying stall logic | Removed 1–2 logic levels |
| Shared, mux-selected equality comparator | Improved WNS from −1.035 to −0.558 ns in that round |
| Two-stage PC enable | Removed one logic level |
| Splitting the PC into four 8-bit instances with replicated inverting LUTs | Reduced local routing congestion |

<figure class="diagram-figure">
  <img src="/images/mips-processor/icache-hit-path.svg" alt="I-Cache fully parallel 32-way tag comparison and 32:1 index mux hit evaluation" loading="lazy">
  <figcaption><strong>Figure 5.</strong> Moving I-Cache tag and valid arrays into flip-flops with 32 parallel comparators per way removes the 23-bit comparison from the index-dependent critical path, leaving only a 1-bit 32:1 select.</figcaption>
</figure>

<figure class="diagram-figure">
  <img src="/images/mips-processor/icache-critical-path.svg" alt="I-Cache fetch critical path reduction from 12-13 logic levels to 8 levels and timing closure at 117.65 MHz" loading="lazy">
  <figcaption><strong>Figure 6.</strong> Critical-path reduction from 12–13 logic levels down to 8 levels, followed by deterministic timing closure at 117.65 MHz once remaining slack became routing-dominated.</figcaption>
</figure>

After three rounds at 125 MHz, WNS plateaued at **−0.342 ns**, with routing accounting
for **69–83%** of the delay on the failing paths. At that point, trimming more logic
gave diminishing returns, so I stepped the target back to **117 MHz**, where the
design closed cleanly with **+0.16 ns WNS** (**56% faster** than my initial 75 MHz build).

A few ideas looked promising on paper but didn't survive implementation:

| Attempt | Why I dropped it |
|---|---|
| D-Cache | Added a combinational-read path with −1.086 ns WNS, and memory traces of the crypto kernel were too random to get meaningful cache reuse |
| Sequential-read SRAM prefetch | Dropped timing to −1.134 ns WNS |
| Further crypto-kernel tuning | Trace analysis showed 21 instructions per round taking 26.4 cycles, with two random word loads taking ~20% of cycles; no clear microarchitectural win left without hurting timing |

## FPGA Debugging and Timing Margin

Running on real hardware surfaced issues that simulation never caught. Widening the
SRAM read window from 20 ns to 30 ns and holding addresses for 40 ns fixed load data
corruption and random boot failures. I also tracked down a synthesis quirk in a read
multiplexer spanning multiple blocks.

Even more instructive: a build with **+0.107 ns WNS** passed both simulation and CI
cleanly, yet still hung intermittently on the FPGA. Barely clearing 0 ns WNS wasn't
enough margin on the board, so I kept the 117 MHz build as the timing-closure result
and ran a separate **100 MHz competition build with at least 1 ns of slack**.

## Register Renaming and Two-Wide Issue

After the competition, I extended the core to issue two instructions per cycle while
keeping issue in order.

**Register renaming.** I added a rename table, a free list, and a **48-entry physical
register file** so successive writes to the same architectural register get distinct
physical slots and can be tracked independently while in flight. On its own, renaming
didn't speed up execution since issue remained in order. It mainly served as the
foundation for dual-issue.

<figure class="diagram-figure">
  <img src="/images/mips-processor/register-renaming.png" alt="Register renaming datapath using 32-entry RAT, 48-bit free bitmap, and 48-entry shared physical register file" loading="lazy">
  <figcaption><strong>Figure 7.</strong> Register renaming datapath: source mappings are read from the 32-entry RAT before destination allocation from the 48-bit free bitmap, and old physical registers are freed on writeback or load response.</figcaption>
</figure>

**Two-wide issue.** A **four-entry fetch queue** pairs adjacent instructions whenever
they are independent and the second fits slot 1. Slot 0 handles the full ISA, while
slot 1 takes plain ALU operations (no loads, stores, branches, multiply, or divide).
The physical register file uses four read ports and three write ports.

<figure class="diagram-figure">
  <img src="/images/mips-processor/dual-issue.png" alt="Two-wide in-order issue pipeline with Lane 0 full ISA, Lane 1 simple ALU, shared PRF, and LSU" loading="lazy">
  <figcaption><strong>Figure 8.</strong> Two-wide in-order issue pipeline: the fetch queue head pairs with an independent simple ALU instruction across Lane 0 and Lane 1, sharing the 4R/3W physical register file and single-port LSU.</figcaption>
</figure>

Branches still resolve in decode, with delay-slot logic handling all three cases:
paired with the branch, sitting in the fetch queue, or not fetched yet. During
bring-up, I also swapped out a ring-buffer free list for a 48-bit bitmap after hitting
subtle allocation and release bookkeeping bugs.

**Profiling and follow-up tuning.** The first working dual-issue build hit an IPC of
0.81. Performance counters pointed straight to the next two bottlenecks: MATRIX spent
**40%** of cycles waiting on pending loads, while STREAM lost **19%** to fetch
bubbles. Adding a **load fast path** (submitting the SRAM request in the issue cycle)
and an **eight-entry direct-mapped BTB** (checked at D-stage branch resolution) cut
another **12.6% off MATRIX** and **14.9% off STREAM**.

<figure class="diagram-figure">
  <img src="/images/mips-processor/btb-fetch.png" alt="Eight-entry direct-mapped branch target buffer with decode-stage verification and delay-slot handling" loading="lazy">
  <figcaption><strong>Figure 9.</strong> Eight-entry BTB integrated into fetch to eliminate loop-branch bubbles, verified in decode with flush/redirect logic that preserves the MIPS delay slot.</figcaption>
</figure>

### Cycle-Level Results

The table below compares **the same RTL with dual-issue toggled on and off** (measured
on a later testbench, separate from the earlier LSU measurements):

| Benchmark | Single issue | Two-wide issue | Cycle reduction |
|---|---|---|---|
| STREAM — copy 256 words | 8.54 cycles/word | **5.64 cycles/word** | **33.9%** |
| MATRIX — 256 element products | 17.59 cycles/element | **14.69 cycles/element** | **16.5%** |
| 16×16 matrix multiplication, 4,096 MACs | 17.22 cycles/MAC | **13.03 cycles/MAC** | **24.3%** |
| Pointer chase, 8 dependent loads | 7,030 cycles | **6,576 cycles** | **6.5%** |
| Pure-ALU counted loop | 1,147 cycles | **919 cycles** | **19.9%** |

<figure class="diagram-figure">
  <img src="/images/mips-processor/benchmark-progression.png" alt="Step-by-step simulation cycle reduction across LSU, Rename, 2-Wide, Fast Load, and BTB on STREAM and 16x16 matrix multiply" loading="lazy">
  <figcaption><strong>Figure 10.</strong> Step-by-step simulation cycle progression: STREAM drops 46.4% from the pre-extension baseline (2,697 → 1,445 cycles), and 16×16 matrix multiplication drops 28.5% from the rename baseline (74,633 → 53,375 cycles).</figcaption>
</figure>

As expected, the speedup tracks how much independent work sits in the instruction
stream: a dependent pointer chase gives few pairing opportunities, whereas streaming
and matrix loops pair well. These numbers are simulation cycle counts; I haven't
re-closed timing for the two-wide core yet, so wall-clock speedup will also depend on
the final clock frequency.

### Verification and Remaining Limits

To verify the extended core, I wrote a Python ISA reference model, a random generator
producing 150-instruction programs with branches and counted loops, and a differential
checker comparing all 48 physical registers, the rename map, and the first 1,024 words
of memory.

The two-wide core passed **10 random seeds** and single-issue passed **6**, alongside
directed benchmarks and SoC boot tests. Differential testing caught **21 RTL bugs and
5 testbench bugs**, including a delay-slot bug in my own reference model.

Even after the load fast path and BTB, MATRIX still spent **36%** of cycles waiting on
load data because in-order issue can't let younger independent instructions jump ahead
of a blocked consumer. Moving to out-of-order issue would be the natural next step,
though it would require a full scheduler and precise recovery logic.

## Summary

| Item | Result |
|---|---|
| ISA | 47 MIPS instructions |
| Single-issue timing closure | 75 → **117 MHz (+56%)**, +0.16 ns WNS |
| Competition build | **100 MHz**, ≥1 ns timing margin |
| CPI | **1.16** |
| Earlier LSU benchmarks | STREAM ~6–7 cycles/word; MATRIX 9–10 cycles/MAC; crypto kernel ~26 cycles/round |
| Dual-issue benchmarks (separate testbench) | STREAM **5.64 cycles/word**; 16×16 matrix multiplication **13.03 cycles/MAC** |
