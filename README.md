# AlgoTrading – Signal-Driven Trading Platform (Landing)

A **console-first, signal-driven trading platform landing page** designed to explain *how professional algo trading workflows actually work* — without marketing noise or gimmicks.

This project focuses on **clarity, transparency, and trust**, targeting experienced traders, product teams, and recruiters evaluating system thinking and UI maturity.

---

# What This Is

This is **not** a fake trading app.

It is a **high-fidelity landing experience** that visually communicates:

- How event-driven trading works
- What happens behind the scenes (signals → risk → simulation → execution)
- Why safety, auditability, and discipline matter in algo trading

Designed for:
- Dribbble showcase
- Frontend architecture review
- Product & UX discussions
- UK recruiter portfolio screening

---

# Core Concept

> **Trade with signals, not noise.**

The hero experience is built around a **live terminal metaphor**:
- Streaming market events
- Signal formation
- Risk validation
- Simulation and execution logs
- Audit snapshots

No charts for decoration.  
No meaningless animations.  
Everything has intent.

---

# Design Principles

- **Console-first UX**  
  Feels like a real trading terminal, not a marketing page

- **Safety by design**  
  Read-only exploration before execution

- **Explainable systems**  
  Signals and risk are visible, not hidden behind “AI magic”

- **Professional tone**  
  Built for serious users, not retail hype

---

# Tech Stack

- **React**
- **Vite**
- **Tailwind CSS**
- Plain JavaScript (no unnecessary abstractions)

No UI libraries.  
No animation frameworks.  
Everything intentionally lightweight.

---

#Project Structure

```txt
src/
├── components/
│   ├── landing/
│   │   ├── Hero.jsx
│   │   ├── TopBar.jsx
│   │   ├── Testimonials.jsx
│   │   └── Footer.jsx
│   ├── layout/
│   │   └── Container.jsx
│
├── styles/
│   └── globals.css
│
├── pages/
│   └── Landing.jsx
│
└── main.jsx
