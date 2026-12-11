---
title: "Sophomore Fall — Course Notes"
date: 2025-01-15
description: "What I took, how each course went, and which lectures were worth watching."
weight: 1
---

These notes track how I studied in Microelectronics starting from sophomore year. I wrote them mostly as a log for myself, though if other students find something useful here, even better. I left out my exact grades (they were pretty average anyway), and some of my takes might be off, so take everything with a grain of salt.

This semester I took five major courses: three from my own school, plus two I picked up early from other departments.

### Circuit Analysis

This one is fairly straightforward. It starts with basic analysis methods (nodal and mesh analysis) and then moves to Thevenin's and Norton's theorems, which are the real core of the class. After that comes sinusoidal steady state, where sources switch from DC to AC and you mainly need the impedance formulas for inductors and capacitors.

Then you move on to first- and second-order transient circuits, which boil down to first- and second-order differential equations. For exams, memorize the standard response formulas ahead of time; deriving second-order non-homogeneous ODEs from scratch under time pressure takes way too long. The course wraps up with three-phase power and transfer functions. The math isn't hard, though transfer functions didn't really click for me until I took Analog Circuits later.

**Grading:** No midterm. Attendance is taken every class on Xuexitong and makes up almost the entire participation score, so don't skip. Homework is graded loosely (most people get 90+), though it carries very little weight.

### Mathematical Methods in Physics

The final was pretty approachable, so it's a relatively easy class to score well in. Honestly, I didn't absorb much during the semester and ended up piecing everything together from online lectures before finals.

The course splits into two parts: complex analysis and equations of mathematical physics. For complex analysis, this Bilibili crash course plus the textbook is plenty:
[Complex Functions Crash Course — Complex Numbers and Operations](https://www.bilibili.com/video/BV19M4y1L7hd).

For the PDE part, Shangda Laojiang's videos are about as concise as it gets. To be honest, I still don't fully grasp parts of this section because I crammed right before the exam and memorized the main problem templates. Separation of variables made sense to me, while solving Laplace's equation in cylindrical and spherical coordinates mostly went over my head due to lack of time. Textbook-wise, I much prefer Liang Kunmiao's book over the Lanzhou University edition.

**Later note:** A lot of this course shows up again in later physics and EE classes. Associated Legendre equations come back in quantum mechanics, and Fourier transforms are everywhere in Signals and Systems. It's worth learning properly the first time so you don't have to relearn it from scratch later.

**Grading:** I heard the instructor has since changed, so the grading breakdown may be different now.

### Quantum Mechanics

I struggled a lot with this course. We used Qian Bochu's textbook, and I simply couldn't follow the derivations or get intuition for what the formulas meant. I tried reading Griffiths and then Landau, which helped a little, but because I overloaded my schedule that semester I didn't have time to watch outside lectures and walked away with a half-baked grasp of the subject.

Part of it might be a mindset shift. Our professor told us that in quantum mechanics, you first have to accept the formalism and postulates, and only later worry about deeper justification. Once I stopped fighting that, studying got a bit easier.

**Later note:** If I had to do it again, I'd pair Griffiths with [Lanlan de Buziliangli's Quantum Mechanics lectures](https://www.bilibili.com/video/BV1uV41167vv) (I wouldn't particularly recommend justchan). Focus on understanding rather than rote memorization.

Quantum mechanics runs straight through Solid State Physics and Semiconductor Physics later on, especially the hydrogen atom, spin, and angular momentum. If your foundation here is shaky, Solid State Physics is going to hurt. Speaking from painful experience, if you feel lost after this class, use the break to patch the gaps.

**Grading:** Same rule as Circuit Analysis: do not skip class. Missing attendance points hurts your grade fast, and turn homework in on time.

### Signals and Systems

My final grade isn't out yet, though the exam itself wasn't too bad. There was a 5-point question on 5G multiplexing that I hadn't read, so I probably dropped those points.

I took this course with the School of Information. To me it mostly felt like grinding through Fourier, Laplace, and Z-transforms. I can work the algebra and solve exam problems, yet I never really developed intuition for what moving from the time domain to the frequency domain actually buys you, or how it connects back to real circuits.
