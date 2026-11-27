# BYD Seal AWD – Digital Twin (Team T23)

Interactive simulator built from our 23EEE361 Unit 1, 2 and 3 workbooks. Single file, no installs, no internet needed.

## Run it
Double-click `index.html`.

## Put it on GitHub Pages
1. Create a new public repository (for example `seal-digital-twin`).
2. Upload `index.html` (and this README) to the main branch.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After about a minute the site is at `https://<your-username>.github.io/seal-digital-twin/`.

## Modes
- Set conditions: choose a speed, grade, wind, payload, A/C load and regeneration fraction, change them while it runs.
- Drive cycle: MIDC, stop-and-go, steady 80 and 120 km/h.
- Free drive: accelerator and brake (W/S keys), cruise control, 0-100 km/h timer.
- Fast charge: constant-power DC charge.

## What it models
- Unit 1: force balance, drivetrain efficiency chain, regeneration, MIDC drive cycle.
- Unit 2: 172S1P LFP pack, Coulomb counting, I²R heat, DC fast charge.
- Unit 3: SiC inverter loss model, d-q motor torque-speed envelope.

With default settings it reproduces the workbook numbers (validation table at the bottom of the page).
The 800 V pack option and the open-circuit-voltage curve are extensions, not workbook results.


## Live scene (v3)
The top of the page is an animated cutaway of the car: spinning wheels, road tilting with the grade, wind streaks, pitch under acceleration, passengers and roof load from the payload slider.
X-ray shows the 172S battery filling by SoC, both motors and inverters, and power cables whose flow reverses on regeneration (blue) and turns yellow when charging. Brake discs glow with friction-brake power. Night mode adds headlights. Graphs are grouped in tabs below the scene.
