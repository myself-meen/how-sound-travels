# 🌊 AERO-ACOUSTICS LAB: Kids Guided Sound Adventure & Antigravity Playground

> **An interactive, single-file, production-grade web application & educational game that simulates longitudinal sound wave dynamics, real-time music frequency decomposition, and acoustic levitation standing wave physics.**

![License](https://img.shields.io/badge/License-MIT-emerald.svg)
![Format](https://img.shields.io/badge/Delivery-Single--File%20index.html-pink.svg)
![Physics](https://img.shields.io/badge/Physics-Longitudinal%20%26%20Non--Linear%20Radiation-cyan.svg)
![Web Audio API](https://img.shields.io/badge/Audio-Web%20Audio%20API-purple.svg)
![Canvas 2D](https://img.shields.io/badge/Canvas-60%20FPS%20HTML5-coral.svg)

---

## 🌟 Project Overview

**AERO-ACOUSTICS LAB** transforms complex acoustic physics into a visually stunning, multi-level arcade game designed for both curious beginners/kids and advanced physics enthusiasts. 

Unlike generic wave visualizers that render transverse (vertical) waves, **Aero-Acoustics Lab** models authentic **longitudinal air molecule dynamics**—where particles bump into their neighbors horizontally back and forth in a game of "molecule tag", passing energy across space while remaining in their undisturbed equilibrium coordinates.

Under the hood, the engine is grounded in strict thermodynamic equations (Laplace Speed of Sound correction, specific acoustic impedance, $90^\circ$ pressure-displacement phase shifts, non-linear acoustic radiation force wells, and the $194\text{ dB SPL}$ atmospheric vacuum limit). On the surface, it features a dark editorial brutalist UI with neon accents, a 5-step guided story journey, custom MP3/WAV song spectrum analysis, and a 1-octave retro synth keyboard!

---

## ✨ Key Features & Arcade Levels

### 🚀 1. Guided Story Journey HUD
- A top-bar step navigator (**Steps 1–5**) that guides kids and beginners through the story of sound:
  - **Step 1: The Air Molecule Tag Game 🌊** — *How molecules bump into neighbors and bounce back in place.*
  - **Step 2: Pitch & Wiggle Speed 🐭 vs 🐘** — *Fast mouse squeaks vs. deep elephant rumbles.*
  - **Step 3: Music, Bass & Treble 🎵** — *How real songs push air molecules.*
  - **Step 4: Sound Speed Race ⚡** — *Why sound travels faster in liquids and solids.*
  - **Step 5: Antigravity Tractor Beam 🛸** — *Trapping space dust in mid-air acoustic wells.*
- Automatically transitions canvas tabs and telemetry as you progress!

### 🌊 Level 1: Molecule Tag (Longitudinal Wave Physics)
- **1,200 Air Molecules**: Simulated grid of 40 columns $\times$ 30 rows with thermal Brownian motion jitter.
- **Particle Vector Colors**:
  - **Neon Pink (`#FF1A6B`)**: Rightward horizontal velocity ($+v_x$).
  - **Electric Cyan (`#00E5FF`)**: Leftward horizontal velocity ($-v_x$).
  - **Dimmed Gray (`#71717a`)**: Resting displacement nodes.
- **Squish & Stretch Density View**: Heatmap rendering dynamic excess pressure $P(x,t) = P_0 \sin(kx - \omega t)$ with exact $90^\circ$ phase shift relative to displacement $s(x,t) = A \cos(kx - \omega t)$.

### 🎵 Level 2: Music & Bass Lab (Custom Song Upload & FFT Visualizer)
- **🎵 Upload Your Own Song**: Drop any local **MP3/WAV** file to decompose your music live into Bass, Mids, and Treble waves!
- **Built-In Presets**: Deep 808 Bass Drop ($60\text{ Hz}$) and High Chiptune Arpeggio ($1200\text{ Hz}$).
- **1-Octave Arcade Synth Piano**: Interactive keyboard notes (C4 to C5) with warm dual-oscillator synthesis (Sine + detuned Triangle) and ADSR envelope gain.
- **Live 3-Band FFT Spectrum**: Real-time meters tracking **BASS %** ($<250\text{Hz}$), **MIDS %** ($250-2\text{kHz}$), and **TREBLE %** ($>2\text{kHz}$).
- **Dynamic Color Tinting**: Molecule color shifts live between Hot Coral 🔥 (Bass drops), Electric Purple 💜 (Mids), and Electric Cyan ⚡ (Treble).
- **⏹️ STOP MUSIC Button**: Clear 1-click audio pause/reset control.

### ⚡ Level 3: Sound Speed Race
- Side-by-side material speed comparison:
  - **Air 🌬️**: $343.5\text{ m/s}$ (Gas phase at 20°C).
  - **Water 🌊**: $1,480.0\text{ m/s}$ (Liquid phase — 4.3x faster).
  - **Steel ⚙️**: $5,960.0\text{ m/s}$ (Solid phase — 17.3x faster!).
- Explains why solid molecules packed shoulder-to-shoulder transfer kinetic energy instantaneously.

### 🛸 Level 4: Acoustic Tractor Beam (Antigravity Levitation)
- **Standing Wave State Transition**: $y(x,t) = 2A \sin(kx) \cos(\omega t)$.
- **Standing Node Overlay**: Dotted cyan lines highlighting exact zero-displacement nodes (`NODE 0, NODE 1, NODE 2...`).
- **Antigravity Acoustic Levitation**: Cranking power above **$140\text{ dB SPL}$** activates non-linear radiation force wells $F_{\text{rad}} = -C \sin(2kx)$ that overcome gravity ($g = 9.8\text{ m/s}^2$) and trap 20 floating space dust particles in mid-air!

### 📚 Beginner Sound Dictionary
- Click **`SOUND DICTIONARY 📚`** to open kid-friendly explanations for *Pitch*, *Loudness*, *Bass*, *Treble*, *Medium*, and *Acoustic Levitation*.

### 🔬 Science Blueprint Drawer [F1]
- Monospace side drawer (press **`F1`** or click **`SCIENCE MATH 🔬 [F1]`**) featuring ground-truth equations:
  - Laplace Speed of Sound Correction: $c = \sqrt{\gamma R T / M}$
  - Specific Acoustic Impedance: $Z_0 = \rho c$
  - Longitudinal Wave Displacement & Pressure Phase Shift: $s(x,t) = A \cos(kx - \omega t)$, $P(x,t) = P_0 \sin(kx - \omega t)$
  - Standing Wave Acoustic Radiation Force: $F_{\text{rad}} = -C \sin(2kx)$
  - Atmospheric Vacuum Limit: $194\text{ dB SPL}$ ($P_0 = 101,325\text{ Pa} = 1.0\text{ atm}$)

---

## 🛠️ Technology Stack

- **Core Structure & Logic**: HTML5, Vanilla JavaScript (ES6+), Web Audio API, HTML5 2D Canvas.
- **Styling**: [Tailwind CSS](https://cdn.tailwindcss.com) (CDN) with dark mode glassmorphism and custom CSS keyframe animations.
- **Animations**: [GSAP 3.12](https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js) for layout entry transitions and page view switches.
- **Typography**: Google Fonts (*Geist Mono* & *Inter*).
- **Icons**: [Lucide Icons](https://unpkg.com/lucide@latest).

---

## 🚀 Quick Start / Local Setup

Because the application is 100% self-contained in a single file, **no npm install or build step is required!**

### Option A: Open Directly in Browser
Simply double-click `index.html` or drag it into any modern web browser (Chrome, Edge, Firefox, Safari).

### Option B: Local Web Server (Recommended for Web Audio API & Mic Access)

Using Node.js (`npx`):
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/how-sound-travels.git
cd how-sound-travels

# Start local server
npx serve -l 8080 .
```

Or using Python:
```bash
python -m http.server 8080
```

Open `http://localhost:8080` in your web browser.

---

## 🌐 Instant One-Click Deployment

This project is optimized for instant deployment without build pipelines:
- **Netlify Drop**: Drag and drop `index.html` directly onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **GitHub Pages**: Upload `index.html` to a GitHub repo and enable GitHub Pages in repository settings.
- **Vercel**: Deploy directly via Vercel CLI or web dashboard.

---

## 🔬 Mathematical Physics Foundations

$$\begin{aligned}
\text{Speed of Sound (Air):} \quad & c(\theta) = 331.3 + 0.606 \cdot \theta \quad [\text{m/s}] \\
\text{Air Density (Ideal Gas):} \quad & \rho(T) = \frac{P_{\text{ambient}}}{R_{\text{specific}} \cdot T_{\text{Kelvin}}} \quad [\text{kg/m}^3] \\
\text{Specific Impedance:} \quad & Z_0 = \rho \cdot c \quad [\text{Rayls}] \\
\text{Longitudinal Displacement:} \quad & s(x,t) = A \cos(k x - \omega t) \\
\text{Acoustic Excess Pressure:} \quad & P(x,t) = P_0 \sin(k x - \omega t) \quad (90^\circ \text{ phase shift}) \\
\text{Acoustic Radiation Force:} \quad & F_{\text{rad}} = -C \sin(2 k x) \quad (\text{SPL} \ge 140\text{ dB})
\end{aligned}$$

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.

Developed with ❤️ for Creative Frontend Engineers, Educators, & Science Enthusiasts!
