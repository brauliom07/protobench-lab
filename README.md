# ⚡ ProtoBench Lab

A browser-based, trackpad-friendly virtual electronics lab bench built for college Circuits and Analog Electronics coursework. Zero installs, zero accounts—just open and wire.

### 🚀 [Launch ProtoBench Lab](https://brauliom07.github.io/protobench-lab/)
> **Note:** Designed for laptop and desktop browsers (optimized for trackpad pan & pinch-to-zoom).

---

## 🛠️ Key Features

### Lab-Grade Instruments
* **Oscilloscope:** Dual-channel live waveforms, draggable Time/Volt cursors ($\Delta t$, $1/\Delta t$, $\Delta\phi$, $\Delta V$), X-Y Lissajous mode, `CH1 − CH2` math trace, and live Radix-2 FFT spectrum.
* **Bode Plotter:** 80-point logarithmic AC frequency sweep with automatic $-3\text{ dB}$ cutoff ($f_c$) detection and hover crosshairs.
* **Function Generator:** True $50\,\Omega$ vs. High-Z output modes, Sine/Square/Triangle/Ramp waves, duty cycle, and invert.
* **Dual-Rail Power Supply:** $\pm 30\text{ V}$ tracking rails with CC/CV current limiting.
* **Bench Extras:** Digital Multimeter (with continuity beep), Mini Curve Tracer (I-V sweeps), and Logic Probe.

### Breadboards, Parts & Arduino
* **Multi-Breadboard Workbench:** Spawn and drag multiple solderless breadboards with cross-board wiring and 90° orthogonal routing.
* **Analog & Digital Parts:** Resistors (live 4-band color codes), capacitors, inductors, diodes, Zeners, LEDs, BJTs (NPN/PNP), MOSFETs (NMOS/PMOS), LM741 Op-Amps, NE555 timers, and 74xx logic DIPs.
* **Arduino Uno IDE:** Wire directly to `D0–D13` and `A0–A5` using beginner-friendly **Blocks**, **Split View**, or **C++**, complete with a live Serial Monitor.

### Study, Safety & Export Tools
* **🛡️ Bench Coach:** Calm, non-judgmental warnings for short circuits, warm resistors, and backwards or overdriven LEDs.
* **Lab Practical Prep:** Toggle **Real-World Imperfections** (±5% tolerances, rail droop, noise) or **Fault Mode** to practice hunting down hidden circuit bugs.
* **Exports:** Save/Load `.json` circuits, export `.csv` data (Scope & Bode), generate LTspice `.cir` netlists, view Auto-Schematics (SVG), or grab a one-click **Lab Report PNG Snapshot**.

### Interface & Themes
* **Visuals:** Default **PCB Green** theme (plus **Dark Bench**, **Blueprint**, and **Daylight Lab**), electric-arc current flow (`⚡ Flow`), and movable wire endpoints.
* **Modular Layout:** Minimize any instrument to the dock or collapse sidebars with interactive **Alligator Clip** retainers (`Shift+M` to minimize/restore all).

---

## 💻 Running Offline
Download `index.html` from this repository and double-click it to run ProtoBench Lab completely offline in Chrome, Edge, or Firefox.

---

## ☕ Support the Project
ProtoBench Lab is completely free for students. If it saved you time on a lab report, you can drop a tip in the jar:

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/505am)
