# Physics Lab Practical Exam Trainer

**Live site:** https://devjava0.github.io/physics-lab-trainer/

An interactive web trainer for the Physics 281 practical exam at King Abdulaziz University. I built it because I needed to practise the lab experiments for the practical exam but could not go back to the lab.

## What it does

The trainer covers 7 experiments. Each one takes the student through 4 stages:

1. **Lesson**: short cards with the idea, the formulas and quick-check questions.
2. **Demonstration**: the experiment runs step by step, with an explanation of each step.
3. **Guided practice**: the student does the experiment, with live hints and the next control highlighted.
4. **Practical exam**: no hints. At the end, the student gets a score out of 100 across 9 skill areas, and a report of mistakes and steps to repeat.

Other features:

- Full Arabic and English interface, with right-to-left layout in Arabic.
- Simulated readings that change on every attempt.
- Targeted feedback for common mistakes, such as measuring to the wrong point or dividing the slope the wrong way.

## Experiments

| # | Experiment | Page |
|---|---|---|
| 1 | Measurements (vernier caliper and micrometer) | `exp1-measurements.html` |
| 2 | Force Table | `exp2-force-table.html` |
| 5 | Newton's Second Law | `exp5-newtons-second-law.html` |
| 6 | Static Friction | `exp6-static-friction.html` |
| 7 | Kinetic Friction | `exp7-kinetic-friction.html` |
| 9 | Hooke's Law | `exp9-hookes-law.html` |
| 10 | Simple Pendulum | `exp10-simple-pendulum.html` |

## How it is built

Plain HTML, CSS and JavaScript, one self-contained file per experiment, with no build step. Built with AI-assisted development.

All readings are simulated. They are not real laboratory readings.

Built by Jana Alsulami.
