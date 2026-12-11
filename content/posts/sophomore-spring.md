---
title: "Sophomore Spring — Course Notes"
date: 2025-07-15
description: "Analog circuits, electromagnetics, solid state physics, and computer organization, plus what went wrong with how I was studying."
weight: 2
---

My study habits actually slipped a bit compared to last semester. On paper, taking four major courses (Computer Organization, Engineering Electromagnetics, Solid State Physics, and Analog Circuits) should have been lighter than sophomore fall, yet I constantly felt behind.

Looking back, two things caused it. First, right at the start of the semester I spent over a month self-studying analog ICs and digital logic (mostly to prepare for Computer Organization), which put me behind on my actual classes. Worse, because I had skimmed some of the material earlier, I assumed I could tune out during lectures. There's a huge difference between passively reading and actually working through problems. Concepts only really stick when you sit down and solve exercises.

Second, I kept getting distracted by my phone in class. Once I had trouble following a lecture, I'd pull out my phone out of habit, even when I didn't have a single message. Losing class time like that wrecked my efficiency and made the whole semester way more stressful than it needed to be.

Three lessons I'm taking into next semester:

1. Put the phone away during class. Mindlessly checking it kills focus more than anything else.
2. Actually use lecture time to keep up with the pace instead of letting backlogs pile up.
3. Sit in the front rows. It sounds silly, but sitting near the front genuinely improved both my focus and my grades.

Here is how each course went, along with the grading pitfalls to watch out for.

### 1. Analog Circuits

I recommend watching this Bilibili series: [Analog Circuits Course Overview (2024)](https://www.bilibili.com/video/BV1rsHmemE3K). The explanations are clear and walk through plenty of worked examples, which suited me much better than our regular lectures.

For exams, both the midterm and final pull heavily from the instructor's slides, including homework sets, review slides, and regular lecture examples. He also assigns extra problems that aren't in the textbook and goes over them on slides in class; take photos of those, since he doesn't always upload them. Before the midterm I ignored the slides, worked through textbook problems instead, and completely bombed the exam. By the final I knew what to focus on and did much better (and I'm glad I pestered him into uploading the solution slides for the later chapters).

**Grading:** The rubric is unusually strict: 30% participation, 35% midterm, 35% final. He takes roll almost every single class; get caught missing once and your participation score drops below 90. Homework standards are just as harsh: if even one assignment misses an A+, your participation grade drops below 81. Don't skip class, draw every circuit neatly with a ruler, and write out clear explanations. The wildest part is that he didn't actually tell us this grading breakdown until the very last class of the semester.

### 2. Engineering Electromagnetics

This course was taught by our department vice-chair, and he's a great lecturer; the front rows were always packed. Studying for it comes down to doing problems, over and over.

We used Xi'an Jiaotong University's Chinese translation of a foreign textbook, which is quite readable. The first eight chapters cover electrostatics and magnetostatics (mostly familiar physics, just with trickier problems), and only the last four chapters introduce new material on electromagnetic wave propagation in conductors and dielectrics. The exam draws directly from end-of-chapter problems.

**Grading:** The arithmetic in the textbook exercises gets ugly, but don't just copy answers. Work through the numbers on a calculator yourself. The final reuses the exact textbook problems, and messing up the calculation costs far more than a point or two (several people around me learned that the hard way). Attendance is checked via occasional random sign-in sheets worth 10 points.

### 3. Solid State Physics

For this course, watch Fan Xiaolong's videos. He has both full lecture recordings and a problem-walkthrough series; the problem walkthroughs are shorter and summarize the key concepts neatly. Energy band theory is the core of the course. If you get through all of his walkthroughs, you'll be in good shape for the final.

**Later note:** Solid State Physics sits directly on top of Quantum Mechanics. If quantum felt shaky, band theory will feel brutal. One workaround that helped me: read Chapter 1 of Semiconductor Physics and watch a few intro videos on bands first, then come back to Solid State Physics.

### 4. Computer Organization

This is the one class where I really felt I let my teammates down. The centerpiece project is building a CPU, and because I hadn't taken digital logic or done any embedded/hardware work yet, I had no idea where to start and barely contributed to the team. That's what convinced me to learn FPGA development properly over the summer.

The labs make up the bulk of the course and are genuinely fun, just make sure you learn digital logic before signing up. For lectures, Wangdao's Computer Organization videos on Bilibili cover everything you need.

**Grading:** Very few people fail; School of Information courses tend to grade generously.

---

**Update (April 25, 2026):**

I casually applied for a Huawei summer internship in ASIC physical backend design just to test the waters, somehow passed the written test, and suddenly had an interview scheduled right after May Day. That forced me to face a harsh reality: I had almost nothing concrete to put on my resume, partly because our major has very few large engineering projects.

Then I remembered the Verilog CPU project from Computer Organization. Even the Huawei recruiter mentioned it carries real weight if done well. Since I hadn't been able to write it back in sophomore year, I spent a week grinding from scratch and built a 5-stage pipelined MIPS CPU supporting about 10 instructions, with data and control hazards resolved. Next I plan to add exceptions, interrupts, and a cache, and eventually try booting an OS.

Here are the resources that helped me get up to speed:

- [Teach You to Write a Simple CPU (教你写一个简单的CPU)](https://www.bilibili.com/video/BV1pK4y1C7es) — I followed this whole series and paused to code alongside it. There are a few bugs along the way, but the point is picking up the design flow. Be patient, and use AI tools when you get stuck.
- [Computer Organization in Simple Terms (Taiwan)](https://www.bilibili.com/video/BV1554y1s7LS) — Short, clear refresher if your computer organization basics are rusty.
- [Computer Architecture — Prof. Huang Tingting, National Tsing Hua University](https://www.bilibili.com/video/BV1r4411s7Hj?p=36) — Covers the same topics in more depth.
- Reference textbook: *Computer Organization and Design: The Hardware/Software Interface*.

One piece of advice I wish I'd heard earlier: make sure you have at least one solid project you can talk through before the spring semester of junior year.
