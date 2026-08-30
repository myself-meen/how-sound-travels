# AERO-ACOUSTICS LAB: Master Implementation Plan

"AERO-ACOUSTICS LAB: Particle Dynamics & Acoustic Levitation" is a single-file, production-grade, highly interactive acoustic physics simulation and web application built with HTML5 Canvas, Web Audio API, Tailwind CSS, GSAP, and Lucide Icons.

---

## Technical Architecture & Core System Modules

```
+--------------------------------------------------------------------------------------------------------+
|                                    AERO-ACOUSTICS LAB ENGINE                                          |
+--------------------------------------------------------------------------------------------------------+
                                                   |
         +-----------------------------------------+-----------------------------------------+
         |                                         |                                         |
+------------------+                    +---------------------+                    +------------------+
|   PHYSICS CORE   |                    |    AUDIO ENGINE     |                    |   UI & CANVAS    |
| (Thermodynamics, | <--- Frequency --- | (Web Audio API Synth| --- Telemetry ---> |  (60 FPS HTML5   |
| Wave Prop, dB &  |      & Amplitude   |  & Mic Fast Fourier |                    | Canvas Grid &    |
| Levitation Wells)|                    |     Transform)      |                    |  GSAP Controls)  |
+------------------+                    +---------------------+                    +------------------+
         |                                         |                                         |
         v                                         v                                         v
+------------------+                    +---------------------+                    +------------------+
| 1200+ Molecules  |                    | Real-time Mic Pitch |                    | Dark Editorial   |
| & Lev Trap Force |                    | & Oscillator Nodes  |                    | Cyber-Brutalism  |
+------------------+                    +---------------------+                    +------------------+
```

---

## 1. Physics Engine Specifications

### A. Wave Propagation & Pressure Dynamics
- **Longitudinal Particle Displacement**:
  $$s(x,t) = A \cdot \sin(\omega t - k x)$$
  *Oscillation is strictly horizontal (parallel to wave travel vector).*
- **Dynamic Excess Pressure**:
  $$P(x,t) = P_0 \cdot \cos(\omega t - k x) \quad \text{where } P_0 = A \cdot B \cdot k$$
  *Displacement and pressure waves remain exactly $90^\circ$ ($\pi/2$) out of phase.*
- **Visual Modes**:
  - **Displacement View**: Color-coded velocity vector map (Neon Pink highlight at peak speed).
  - **Pressure View**: Compression zones glow Electric Emerald ($#10B981$), Rarefaction zones darken to Void ($#070708$).

### B. Thermodynamic Medium Calculations
- **Speed of Sound in Gas (Air NTP)**:
  $$c_{\text{air}} = 331.3 + 0.606 \cdot \theta \quad (\theta = ^\circ\text{C})$$
  $$\rho_{\text{air}} = \frac{P_{\text{ambient}}}{R_{\text{specific}} \cdot T_{\text{Kelvin}}} \quad (R_{\text{specific}} = 287.058 \text{ J/kg}\cdot\text{K})$$
  $$Z_0 = \rho \cdot c \quad (\text{Specific Acoustic Impedance})$$
- **Medium Presets**:
  - **Air**: $c_0 = 343\text{ m/s}, \rho = 1.2\text{ kg/m}^3$
  - **Water**: $c_0 = 1480\text{ m/s}, \rho = 1000\text{ kg/m}^3$
  - **Steel**: $c_0 = 5960\text{ m/s}, \rho = 7860\text{ kg/m}^3$

### C. Acoustic Levitation & Standing Waves
- **Standing Wave Equation**:
  $$y(x,t) = 2A \cdot \sin(kx) \cdot \cos(\omega t)$$
- **Acoustic Radiation Force ($F^{\text{rad}}$)**:
  - Traps suspended dust/styrofoam particles into velocity nodes (zero horizontal motion, high potential energy acoustic wells) when sound pressure level exceeds **140 dB SPL**.
- **Vacuum Clip Limit**:
  - Hard capped at **194 dB SPL** (where rarefaction pressure reaches total vacuum $0\text{ Pa}$, causing non-linear sawtooth wave clipping).

---

## 2. Interactive Feature Modules

| Module | Feature | Implementation Details |
|---|---|---|
| **Module 1** | **The Wave Field Canvas** | High-performance 2D Canvas rendering ~1200 molecules in real-time grid. Toggles for Displacement vs Pressure rendering. |
| **Module 2** | **1-Octave Synth Piano** | Interactive key surface generating musical notes via `AudioContext` sine oscillators, updating canvas wave frequency live. |
| **Module 3** | **Speak & Sing Mic Input** | `navigator.mediaDevices.getUserMedia` + `AnalyserNode` FFT pitch/volume detector feeding user voice into canvas wave dynamics. |
| **Module 4** | **Thermodynamic Controls** | Real-time sliders for Temperature ($-20^\circ\text{C}$ to $+50^\circ\text{C}$), Medium preset toggles, and Acoustic Power ($0 - 194\text{ dB}$). |
| **Module 5** | **Antigravity Levitation** | Localized standing wave toggle spawning 20 glowing particles that fall under gravity and trap in acoustic nodes when SPL $> 140\text{ dB}$. |
| **Module 6** | **UI Audio FX & GSAP** | Custom synthetic bloops, click audio cues on interactions, and sleek entry animations. |

---

## 3. Design System & Visual Palette

- **Theme**: Cyber-Lab Synthwave / Swiss Audio Gear Minimalism.
- **Palette**:
  - Void Canvas: `#070708`
  - Panel Surfaces: `#121214` with `border-white/10` translucent glassmorphism
  - Displacement Accent: `#FF1A6B` (Neon Hot Pink)
  - Pressure Accent: `#10B981` (Electric Emerald)
- **Typography**: `Geist Mono` for telemetry data readouts + `Inter` for clean editorial UI text.

---

## Proposed Incremental Roadmap

1. **Step 1 (Prompt 1)**: Build self-contained HTML5 shell structure, CDN dependencies, Tailwind layout, glassmorphic header, control panel grids, telemetry readouts, and canvas container.
2. **Step 2 (Prompt 2)**: Implement Math & Physics Core in JavaScript + 60 FPS HTML5 Canvas particle rendering engine (~1200 molecules, displacement & pressure modes, medium thermodynamic engine).
3. **Step 3 (Prompt 3)**: Build Web Audio API Synth Engine (1-Octave Piano, Mic input frequency detector, UI sound micro-effects).
4. **Step 4 (Prompt 4)**: Implement Acoustic Levitation Standing Wave Physics & 20-Particle Antigravity Engine (Node trapping, dB thresholding, vacuum clipping at 194 dB).
5. **Step 5 (Prompt 5)**: Polish, GSAP animations, UI micro-interactions, responsive testing, and final review.

---

## Verification Plan

### Automated Verification
- Validate single-file HTML syntax, CDN scripts loading, Web Audio API context initialization without errors.

### Manual Verification
- Test 60 FPS canvas particle motion across Displacement and Pressure visualization modes.
- Verify exact 90-degree phase shift between displacement and pressure waves.
- Verify speed of sound calculations across Air, Water, and Steel.
- Test synth piano playback, microphone pitch tracking, and levitation trapping when dB exceeds 140 dB.
