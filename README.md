<div align="center">

# UNNC Speeduck · E18X Vespera Ultra (`0.10.7X-Ultra`)

**Next-Gen Experimental FSEC Electric Formula Car Mod for Assetto Corsa (`fsec_e18x_ultra`)**

[![Release](https://img.shields.io/github/v/release/hahaNewman/FSEC-E18X-Ultra-AC?label=Latest%20Release&color=00A8B5)](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Assetto Corsa](https://img.shields.io/badge/Assetto%20Corsa-CSP%20Recommended-orange.svg)](#installation)

<p>
  <a href="https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip">Download Car Pack</a> •
  <a href="#engineering-highlights">Engineering Highlights</a> •
  <a href="#specifications">Specifications</a> •
  <a href="#gallery--liveries">Gallery & Liveries</a> •
  <a href="#installation">Installation</a> •
  <a href="https://github.com/hahaNewman/FSEC-Luogang-2026-AC">Paired Track Repo</a>
</p>

<img src="assets/images/car_3q_front.jpg" alt="UNNC Speeduck E18X Vespera Ultra 3/4 Front" width="92%" />

</div>

---

## Download

Because the full Content Manager package exceeds GitHub's 100 MB single-file Git push limit, the complete archive is hosted in **[GitHub Releases](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)**:

| Package | Filename | Version | Car Folder ID | Size | Download |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **E18X Vespera Ultra** | `E18X_Vespera_Ultra_CM.zip` | `0.10.7X-Ultra` | `fsec_e18x_ultra` | ~131.3 MB | [Direct ZIP Download](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip) |

> **Paired Track Mod**: Check out the separate open-source track repository **[FSEC 2026 Hefei Luogang Park (`v6.6 Slalom 16`)](https://github.com/hahaNewman/FSEC-Luogang-2026-AC)** for matching autocross and endurance testing.
>
> **Open-Source Note**: To preserve the original Content Manager archive checksum untouched, the `.zip` still contains the legacy internal-test notice (`00_版权声明与免责条款_LICENSE.txt`). This project is now officially open-sourced by the author in this repository under the **MIT License** for the Formula Student and Assetto Corsa community.

---

## Engineering Highlights

**`E18X_Vespera_Ultra` (folder ID: `fsec_e18x_ultra`)** is a next-generation experimental Formula Student Electric (FSEC) development car built by **UNNC Speeduck** (University of Nottingham Ningbo China), evolved from `E18_Vespera (107C)`. It uses a standalone car ID so it installs alongside `fsec_e18` without overwriting anything, enabling direct side-by-side AI and lap-time comparisons.

<div align="center">
  <img src="assets/images/render_side.jpg" alt="Studio Render Side" width="49%" />
  <img src="assets/images/render_front.jpg" alt="Studio Render Front" width="49%" />
</div>

1. **Ultra-Lightweight Spaceframe & Low CG Packaging**
   - Preserves the `1,580 mm` wheelbase and `1,250 / 1,230 mm` front/rear tracks.
   - 4130 tubular spaceframe full-aero layout with curb weight reduced to **`195 kg`** (`260 kg` with 65 kg driver), CG height lowered to **`264 mm`**, and unsprung mass reduced to `6.8 kg` (front) / `7.4 kg` (rear) per corner.
2. **EMRAX 228 Powertrain & FSEC Final Drive**
   - Retains the EMRAX 228 torque curve (`220.8 N·m` shaft peak) and power envelope (`72 kW` wheel / `80 kW` competition limit).
   - Final drive ratio optimized from `3.158` to **`4.000`** (`~124.5 km/h` theoretical top speed tailored to FSEC tracks, delivering `+26.7%` low-speed corner-exit thrust).
   - Asymmetric Drexler LSD (default: Power `44%` / Coast `8%` / Preload `5 N·m`).
3. **Next-Gen 3D Suspension Kinematics & Decoupled Compliance**
   - Front/rear roll centers converged to `33.2 mm` / `47.8 mm` with camber gain of `-49.4` / `-47.1 deg/m`.
   - Caster `5.80°` > KPI `5.50°` for negative camber gain under steering, `75.6%` pro-Ackermann, ~`18%` anti-dive / ~`16%` anti-squat, and `< 0.05°` bump steer across full travel.
   - Wheel rates `29 / 34 N/mm` (`~3.25 Hz` ride frequency) paired with dual-blade adjustable ARBs (default `24,000 / 4,000 N/m`) and `TLLTD_front = 51.3%`.
4. **High-Efficiency Venturi Aero & Hoosier R20 Tires**
   - Ride-height-sensitive Venturi undertray with `45.5%` front downforce balance: `CL·A = 4.60 m²`, `CD·A = 1.48 m²` (`L/D = 3.11`).
   - Calspan TTC **Hoosier 43075 16.0x7.5-10 R20** super-soft compound on `10x8J` carbon rims (`DY0 = 1.80`, `DX0 = 1.75`, `38–74°C` rapid warm-up window).
5. **Immersive Details & CSP Scripting**
   - Live steering-wheel digital dash (D/N/R, RPM bar, speed, LSD lock %, brake bias, and ABS/TC pedal indicators).
   - 3 Hz roll-hoop TSAL strobe light, headlights, and CSP ground illumination.
   - Multi-layer synthesized electric motor & helical gear whine audio, plus 75 m acceleration and straight-line braking telemetry logging.

<div align="center">
  <img src="assets/images/car_3q_rear.jpg" alt="E18X Rear Detail" width="49%" />
  <img src="assets/images/render_top.jpg" alt="E18X Top View" width="49%" />
</div>

---

## Specifications

| Parameter | Value |
| :--- | :--- |
| **Car Folder ID** | `fsec_e18x_ultra` |
| **Curb Weight / With Driver** | `195 kg` / `260 kg` |
| **Center of Gravity Height** | `264 mm` |
| **Wheelbase / Track (F / R)** | `1,580 mm` / `1,250 mm` · `1,230 mm` |
| **Motor & Drivetrain** | EMRAX 228 (`220.8 N·m`, `96.6 bhp` / `72 kW` wheel), `4.00:1` final drive |
| **Power-to-Weight / 0–75 m Est.** | `2.02 kg/hp` / `3.80 s` |
| **Aerodynamics** | `CL·A = 4.60 m²`, `CD·A = 1.48 m²` (`L/D = 3.11`) |
| **Tires & Rims** | Hoosier 43075 `16.0x7.5-10 R20` on `10x8J` carbon rims |

---

## Gallery & Liveries

Multiple selectable liveries are included out of the box in Content Manager:

| `18_classic_blue` | `18_electric` |
| :---: | :---: |
| <img src="assets/images/skin_classic_blue.jpg" alt="Classic Blue" width="100%" /> | <img src="assets/images/skin_electric.jpg" alt="Electric Green" width="100%" /> |
| **`18_gulf_racing`** | **`18_sakura_pink`** |
| <img src="assets/images/skin_gulf_racing.jpg" alt="Gulf Racing" width="100%" /> | <img src="assets/images/skin_sakura_pink.jpg" alt="Sakura Pink" width="100%" /> |

<div align="center">
  <img src="assets/images/car_side_profile.jpg" alt="Side Profile" width="92%" />
  <br /><br />
  <img src="assets/images/team_luogang_2026.jpg" alt="UNNC Speeduck FSEC 2026 Team" width="92%" />
  <p><em>UNNC Speeduck · 2026 Formula Student Electric China (FSEC)</em></p>
</div>

---

## Installation

1. Download [`E18X_Vespera_Ultra_CM.zip`](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip) from **[GitHub Releases](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)**.
2. **Install (choose one)**:
   - **Content Manager (Recommended)**: Drag and drop the `.zip` file directly into Content Manager and install.
   - **Manual**: Extract the `content/` folder inside the archive into your Assetto Corsa root directory (e.g., `...\steamapps\common\assettocorsa\`).
3. **Recommended CSP Settings**:
   - Tested with **Custom Shaders Patch (`0.3.2-preview2`)**.
   - Enable **Extended Physics**, **Car Scripts**, and **Lighting FX** for the 3 Hz TSAL strobe, live steering-wheel dash, and headlights.
4. **Setup Note**:
   - Load the **Default Setup** on your first pit visit to avoid inheriting stale setup values.
   - Additional engineering notes (Chinese) are available in [`docs/E18_Readme_CN.txt`](docs/E18_Readme_CN.txt).

---

## Repository Structure

```text
FSEC-E18X-Ultra-AC/
├── assets/
│   └── images/                  # Studio renders, showroom shots, livery previews, and team photo
├── docs/
│   ├── E18_Readme_CN.txt        # Detailed physics calibration & changelog (Chinese)
│   └── ui_car.json              # E18X Vespera Ultra vehicle metadata
├── LICENSE                      # MIT License
└── README.md
```

---

## Credits & License

- **Vehicle Modeling, Physics Calibration & Livery Design**: UNNC Speeduck / CDD'S STUDIO ([`hahaNewman`](https://github.com/hahaNewman))
- **License**: Released under the [MIT License](LICENSE).
