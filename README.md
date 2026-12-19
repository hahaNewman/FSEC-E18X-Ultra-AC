<div align="center">

# UNNC Speeduck · E18X Vespera Ultra (`0.10.7X-Ultra-124kW`)

**Next-Gen Experimental FSEC Electric Formula Car Mod for Assetto Corsa (`fsec_e18x_ultra`)**

[![Release](https://img.shields.io/github/v/release/hahaNewman/FSEC-E18X-Ultra-AC?label=Latest%20Release&color=00A8B5)](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)
[![Changelog](https://img.shields.io/badge/Changelog-v0.10.7X--Ultra--124kW-brightgreen.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Assetto Corsa](https://img.shields.io/badge/Assetto%20Corsa-CSP%20Recommended-orange.svg)](#installation)

<p>
  <a href="https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest">Download Car Pack</a> •
  <a href="CHANGELOG.md">Changelog</a> •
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
| **E18X Vespera Ultra (124 kW Edition)** | `E18X_Vespera_Ultra_CM.zip` | `0.10.7X-Ultra-124kW` | `fsec_e18x_ultra` | ~131.3 MB | [Latest Release Download](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest) |

> **What's New in `v0.10.7X-Ultra-124kW`**: See **[`CHANGELOG.md`](CHANGELOG.md)** for full release notes (4-stage `40/60/80/124 kW` Power Map, real aero/drivetrain-calibrated `172 km/h` top speed + selectable final drive ratios, expanded Setup controls, full-speed 5-layer EV motor whine, and high-output 4-color live-switchable front-wing headlights).
>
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
2. **EMRAX 228 4-Stage Power Map (`40 / 60 / 80 / 124 kW`) & Selectable Final Drive**
   - Selectable in-game via **`Setup → ELECTRONICS → MGU-K Delivery`** (and live-switchable on-track via MGU-K hotkey): **`40kW` / `60kW` / `80kW` FSEC Rules (`72 kW` wheel) / `124kW` Unrestricted (`~110.4 kW` wheel / `149 whp`)**, with realistic speed-dependent drivetrain efficiency (`90.2% → 88.8%`).
   - Default final drive calibrated to **`2.833:1` (`51/18`)**, achieving a realistic **`172 km/h`** aero & downforce-loaded rolling-resistance equilibrium top speed (`175.7 km/h` geared @ `6,500 rpm`).
   - 4 selectable final drive ratios in `Setup → GEARS`: **`2.83 / 3.16 / 3.56 / 4.00`** for both high-speed circuits and tight FSEC autocross tracks.
   - Asymmetric Drexler LSD with full `0–100%` Power/Coast & `0–60 N·m` Preload Setup adjustability.
3. **Next-Gen 3D Suspension Kinematics & Full Setup Adjustability**
   - Front/rear roll centers converged to `33.2 mm` / `47.8 mm` with camber gain of `-49.4` / `-47.1 deg/m`.
   - Caster `5.80°` > KPI `5.50°` for negative camber gain under steering, `75.6%` pro-Ackermann, ~`18%` anti-dive / ~`16%` anti-squat, and `< 0.05°` bump steer across full travel.
   - Wheel rates `29 / 34 N/mm` (`~3.25 Hz` ride frequency) paired with dual-blade adjustable ARBs (`24,000 / 4,000 N/m`) and full in-game Setup tuning for **Spring Preload (`5–32 mm`)**, **Camber (`-4.5° ~ +0.5°`)**, **Toe (`-15 ~ +15`)**, dampers, and tire pressures.
4. **High-Efficiency Venturi Aero & HUR 2023C Hoosier R20 / LC0 Tires**
   - Ride-height-sensitive Venturi undertray with `45.5%` front downforce balance: `CL·A = 4.60 m²`, `CD·A = 1.48 m²` (`L/D = 3.11`; squat `CD·A = 1.539 m²` at high speed).
   - Unified with Hunan University FSEC (**`hur_hur2023c`**) TTC tyre model: selectable **`Hoosier 43075 R20`** (default) & **`Hoosier 43075 LC0`** compounds (`DY0 = 1.7804`, `DX0 = 1.6544`, `FZ0 = 667 N`, `6 / 8 psi` static/ideal, `5–16 psi` Setup range, and full 10-LUT TTC thermal/wear/camber curves).
5. **Native FMOD EV Soundbank (`-1 Octave`), 4-Color High-Output Headlights & CSP Scripting**
   - **Native FMOD 3D spatial EV sound** based on the DRE25 FMOD soundbank pitched down 1 octave (`0.5×` via CSP `ac.CarAudioTweak`) with EMRAX 228 `0–6,500 rpm` mapped smoothly across the full FMOD timeline (`0–21,000 rpm`), delivering authentic distance attenuation, Doppler, and replay throttle response.
   - **High-output front-wing illumination + live 4-color switcher** (`L` key toggles Center Main + Dual Side Headlights ON/OFF; **`Extra A`** = GT3 Yellow Fog `2800K`, **`Extra B`** = Ice Blue `10000K`, **`Extra C`** = Racing Green, all OFF = Normal White `6000K`).
   - Live steering-wheel digital dash, 5 Hz red / steady green daylight-calibrated roll-hoop TSAL strobe, and 75 m acceleration/braking telemetry logging.

<div align="center">
  <img src="assets/images/car_3q_rear.jpg" alt="E18X Rear Detail" width="49%" />
  <img src="assets/images/render_top.jpg" alt="E18X Top View" width="49%" />
</div>

---

## Specifications

| Parameter | Value |
| :--- | :--- |
| **Car Folder ID** | `fsec_e18x_ultra` |
| **Version** | `0.10.7X-Ultra-124kW` |
| **Curb Weight / With Driver** | `195 kg` / `260 kg` |
| **Center of Gravity Height** | `264 mm` |
| **Wheelbase / Track (F / R)** | `1,580 mm` / `1,250 mm` · `1,230 mm` |
| **Motor & Power Modes** | EMRAX 228 (`220.8 N·m`), Setup 4-Stage: `40 / 60 / 80 / 124 kW` (`149 whp / 111 kW` wheel) |
| **Final Drive / Top Speed** | `2.83:1` default (`2.83 / 3.16 / 3.56 / 4.00` selectable) · `172 km/h` real aero/RR-limited |
| **Power-to-Weight / 0–75 m Est.** | `2.34 kg/kW` (wheel) / `3.80 s` |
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

1. Download `E18X_Vespera_Ultra_CM.zip` from **[GitHub Releases](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)**.
2. **Install (choose one)**:
   - **Content Manager (Recommended)**: Drag and drop the `.zip` file directly into Content Manager and install.
   - **Manual**: Extract the `content/` folder inside the archive into your Assetto Corsa root directory (e.g., `...\steamapps\common\assettocorsa\`).
3. **Recommended CSP Settings**:
   - Tested with **Custom Shaders Patch (`0.3.2-preview2`)**.
   - Enable **Extended Physics**, **Car Scripts**, and **Lighting FX** for the TSAL strobe, live steering-wheel dash, full-speed EV audio, and 4-color headlights (`L` + `Extra A / B / C`).
4. **Setup Note**:
   - Load the **Default Setup** (`Restore Defaults`) on your first pit visit to avoid inheriting stale setup values.
   - Full version history is available in [`CHANGELOG.md`](CHANGELOG.md); additional engineering notes (Chinese) are available in [`docs/E18_Readme_CN.txt`](docs/E18_Readme_CN.txt).

---

## Repository Structure

```text
FSEC-E18X-Ultra-AC/
├── assets/
│   └── images/                  # Studio renders, showroom shots, livery previews, and team photo
├── docs/
│   ├── E18_Readme_CN.txt        # Detailed physics calibration & notes (Chinese)
│   └── ui_car.json              # E18X Vespera Ultra vehicle metadata (0.10.7X-Ultra-124kW)
├── CHANGELOG.md                 # Full version update log (v0.10.7X-Ultra -> v0.10.7X-Ultra-124kW)
├── LICENSE                      # MIT License
└── README.md
```

---

## Credits & License

- **Vehicle Modeling, Physics Calibration & Livery Design**: UNNC Speeduck / CDD'S STUDIO ([`hahaNewman`](https://github.com/hahaNewman))
- **License**: Released under the [MIT License](LICENSE).
