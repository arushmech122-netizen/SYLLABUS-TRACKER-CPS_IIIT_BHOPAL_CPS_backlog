# Syllabus Tracker — IIIT Bhopal (CSE-CPS, Sem 2 + Sem 1 Backlogs)

A lightweight, serverless, single-file web application to track exam preparation and syllabus progress for **B.Tech Computer Science & Engineering (Cyber Physical Systems) — Semester 2** at **IIIT Bhopal**, with built-in support for selecting and tracking **Semester 1 backlog subjects**.

Instead of rigid daily time slots, this tracker organizes coursework into **dependency-ordered study chunks**, color-coded by priority so you can balance high-focus and light-focus topics effectively.

---

## Features

- **Priority Color-Coding:** Visually separates **Primary (high-focus)** chunks (Rose/Red) from **Secondary (light-focus)** chunks (Emerald/Green).
- **Dynamic Progress Bars:** Live-updating progress bars for **Overall**, **Primary**, and **Secondary** completion—automatically recalculating whenever you add or remove backlog subjects.
- **Customizable Sem 1 Backlogs:** Click **Backlogs** in the header to pick any combination of Semester 1 subjects (**FOCP**, **FOEE / CSE-1004**, **EM-I**, **EPhy**, **P-COMM**). Selected backlogs appear in a dedicated **amber/orange** section with a `BACKLOG` badge and one-click removal.
- **Dependency-Ordered Chunks:** Structured around prerequisite order with collapsible topic breakdowns for each module.
- **Smart Filtering:** Quickly filter cards by `All`, `Primary`, `Secondary`, `Pending`, `Completed`, or `Backlogs`.
- **Dark / Light Mode:** Built-in theme toggle for comfortable late-night study sessions.
- **Backup & Restore (JSON):** Export your progress and selected backlogs as a JSON file, or import a backup on another device.
- **Zero Dependencies / Serverless:** Runs completely in the browser as a single `index.html` file with Tailwind CSS and vanilla JavaScript.
- **Persistent Progress:** Automatically saves state in the browser using `localStorage` (`iiitb_sem2_syllabus_v2`, with automatic migration from `v1`).

---

## Courses Covered

### Semester 2 (Core)
Based on the IIIT Bhopal CSE (CPS) scheme:
- **`CSE(CPS)-2001`** — Engineering Mathematics - II
- **`CSE(CPS)-2002`** — Discrete Structure
- **`CSE(CPS)-2003`** — Digital Logic and Design
- **`CSE(CPS)-2004`** — Data Structure and Algorithms
- **`CSE(CPS)-2005`** — Object Oriented Programming

### Semester 1 (Optional Backlogs)
Selectable from the **Backlogs** modal based on individual requirements:
- **FOCP** — Fundamentals of Computer Programming (C)
- **FOEE (`CSE-1004`)** — Fundamentals of Electrical and Electronics
- **EM-I** — Engineering Mathematics - I
- **EPhy** — Engineering Physics
- **P-COMM** — Professional Communication

---

## Tech Stack

- **HTML5**
- **Tailwind CSS** (via CDN)
- **Vanilla JavaScript** (`localStorage` + JSON Export/Import)

---


