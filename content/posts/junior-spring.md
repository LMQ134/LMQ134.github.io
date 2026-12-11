---
title: "Junior Spring — Course Notes"
date: 2026-07-15
description: "Integrated circuit analysis and design, semiconductor devices, and an internship hunt that changed what I thought mattered."
weight: 4
---

Good news first: I've finished all the required coursework for my degree. Senior year is basically clear of classes aside from my graduation thesis.

That said, junior spring felt pretty chaotic. I spent a huge chunk of the semester hunting for internships and scrambling to build hardware projects, which meant my classwork took a back seat.

### How the Semester Played Out

Over winter break I spent about 45 days studying for IELTS and came out with a 6.0. That wasn't enough for the 6.5 minimum I need, so I'll have to keep studying over the summer and fall to aim higher. Because of English prep, I barely touched my major courses over the break.

From the start of the semester through late March, I prepared for the German APS exam (the academic qualification interview required for applying to German universities). Looking back it wasn't overly hard, but failing would have been costly, so I reviewed almost all my major courses from freshman through junior year.

In April, Huawei came to campus for an internship info session, and that's when I realized summer internship recruiting actually starts in March and April. Huawei was the only company that even came to our school for summer interns, whereas at my high school friends' universities, companies like Hisense, Xiaomi, and ByteDance recruit on campus regularly. Never having thought seriously about summer internships before, I missed a big window just from not knowing the timeline.

In early April I applied to Huawei's ASIC physical backend internship on a whim, mainly because its online written test covered semiconductor physics, whereas the other roles asked for skills I hadn't studied yet. To my surprise, I passed the written test and got an interview.

That was when I realized my resume was completely blank on real projects. Up to that point I had assumed doing well in classes was enough and that competitions or side projects were optional. Our curriculum leans heavily theoretical, with very little hands-on IC work (FPGA, Verilog, Cadence; microcontrollers don't really count), so unless you seek out competitions or a professor's lab on your own, you don't build practical skills. Looking back, I wish I'd realized how much hands-on engineering matters much earlier.

Remembering the CPU project from the School of Information's Computer Organization class, I locked in for about three weeks from mid-April to early May and built a pipelined MIPS CPU from scratch before my interview. I passed the first technical round, then got rejected in the second-round manager interview after getting tripped up on digital IC questions I hadn't reviewed while coding nonstop. By around May 10 it was finally over, and I could catch up on my neglected classes. I did a few more interviews afterward and got a hardware internship offer from H3C, but turned it down since it wasn't closely related to IC design.

Here is how the courses went:

### Analysis and Design of Integrated Circuits

This course crams both digital and analog IC design into a single semester, roughly two-thirds digital and less than a month and a half for analog. Analog raced all the way to Chapter 8 (Feedback, skipping Chapter 7 on Noise), so there was no way to really digest it in class. If you're aiming for graduate-school recommendation (保研) to another university, start studying analog ICs over winter break and try to finish the first 10 chapters before summer camp interviews.

For digital IC, we used Rabaey's *Digital Integrated Circuits: A Circuits and Systems Perspective*. Class stopped at Chapter 6 (CMOS combinational gates), though if you're interested in digital design, keep going through Chapter 7 (sequential circuits) even if the lecture skips it. Xidian University's online courses on Bilibili pair well with the book:

- Chapters 1–5: [Xidian University — Digital Integrated Circuits](https://b23.tv/K0CUbVr)
- Chapters 6–7: [Xidian University — Digital IC Design (Li Yani, Jin Gang)](https://b23.tv/nXJxELK)
- Final review (uses the same Xidian slides): [Digital IC Design Review](https://b23.tv/kPCcjxN)

Just reading the textbook isn't enough for digital IC; join competitions and write Verilog. Timing is the heart of it. Once timing clicks, your RTL gets much better. There's a light, fairly easy midterm after the digital section.

For analog IC, we used Razavi's textbook. Six weeks is nowhere near enough time to absorb it properly, so studying ahead really helps. Lectures covered Chapters 1–6 (up through frequency response) plus Chapter 8 (Feedback), though feedback was barely tested. If you're pressed for time, nail the first six chapters. Prof. Zhang Hong's course from XJTU is great: [Analog CMOS IC Design — Prof. Zhang Hong (Razavi Ch. 1–10)](https://www.bilibili.com/video/BV1SK4y1N7wN). Watch it slowly and ask AI when something doesn't click.

The final is mostly analog with a bit of digital, moderate in difficulty. Past exams help a lot, and grading is fairly lenient.

### Semiconductor Devices

There are no heavy calculations on the final, just conceptual questions, and grading is friendly. We used Streetman's *Solid State Electronic Devices*, which is clean and easy to read. Lectures went up to Chapter 7 (BJTs); since the first five chapters mostly overlap with Semiconductor Physics, there are really only two chapters of new material. Still, take it seriously: MOS and BJT fundamentals follow you whether you go into circuit design or device physics.

Xidian's lectures are great here too:

- Up through MIS: [Semiconductor Physics — Xidian University (Chai Changchun et al.)](https://www.bilibili.com/video/BV1Ce4y1K7fv)
- BJT chapter: [Semiconductor Device Physics I — Xidian University](https://www.bilibili.com/video/BV1WJ411x7Ru)
- MOS chapter: [Semiconductor Device Physics II — Xidian University](https://www.bilibili.com/video/BV1Tc411h7JX)

### Principles of Automatic Control

Offered by the School of Information for EE students. If you're leaning toward analog IC design, definitely take this. It's centered on feedback, which is essential in analog circuits. The teaching and grading in the School of Information section were both solid. One thing to watch out for: its final exam can clash with Physics School exams (mine did, so I had to take a deferred exam).

### Light Electives

A few FPGA-oriented electives (*FPGA Implementation of Digital SoC Systems*, *Advanced FPGA-Based Application Development*, and *Complex Digital Integrated Circuit Design*) have very light workloads. What you get out of them depends entirely on what you build on your own outside class.

### Power Electronics

Occasional attendance checks, no final exam, one presentation at the end. Grading wasn't particularly high.

### Professional Foreign Language

Attendance every class, one English slide presentation, a few quizzes, and in-class Q&A. The quizzes and final are easy; I didn't speak up much in class, so my final score landed in the upper-middle range.

### Computational Physics III

Very light workload (occasional roll call, homework, and one presentation) with generous grading. Worth taking.

### Looking Back

By junior spring, most classmates are deciding between graduate school and going straight into industry. For microelectronics, going to grad school makes a huge difference. With just a bachelor's degree, breaking into IC design is very hard, whereas a master's opens up design roles with much stronger starting pay and long-term growth. Competition is only getting tighter, even for fab roles.

Because our program leans theoretical, you have to build hands-on skills yourself. My advice is to learn digital logic as early as possible (analog can wait for the normal curriculum). Most undergraduate IC competitions rely heavily on digital design, and if you wait until junior fall to finish digital circuits, you're left with only junior spring for competitions, which is cutting it way too close.

Competitions aren't really about resume padding. They force you to learn Verilog, EDA tools, and real debugging. Undergraduates can build digital front-end skills effectively on FPGAs. Wildfire's tutorial series is a good starting point: [Wildfire — ZYNQ-7000 FPGA Verilog Development](https://www.bilibili.com/video/BV139tweXEzT). You don't even need an expensive board at first; simulation is enough, and getting a UART working is a solid milestone. Between tools, I prefer Vivado over Quartus because the workflow is cleaner for beginners. Make sure you write and debug your own RTL early on; letting AI write everything before you understand timing won't actually build engineering judgment.

Once you have basic Verilog down, jump into competitions: FPGA Innovation Contest, Integrated Circuit Innovation Competition (集创赛), Fuwei Cup (复微杯), Loongson Cup (龙芯杯), and so on. At that stage, AI helps a lot for getting moving quickly, as long as you actually read and understand the code it generates.

If you're aiming for digital front-end design, Computer Organization is essential. Building a CPU in Verilog teaches you more about pipelines and system behavior than any textbook alone, and the Loongson Cup is built around exactly that. With AI tools getting stronger every year, though, the bar keeps rising and optimization has become a real grind. Plan at least a full month, ideally during the summer after sophomore year.

If I were starting over, I'd follow this sequence: **Digital Circuits → Computer Organization → Verilog & competitions**.

Digital design is very self-teachable. Analog is a different story: much of the intuition comes from mentorship and hands-on simulation. After finishing Razavi, build circuits and run simulations yourself. I'm still figuring out the analog side myself, so that's about as far as my advice goes there.
