# Changelog · E18X Vespera Ultra (`fsec_e18x_ultra`)

All notable changes to **UNNC Speeduck · E18X Vespera Ultra** for Assetto Corsa (CSP Extended Physics) are documented in this file.

---

## [`v0.10.7X-Ultra-124kW`] — 2026-12-18

### Powertrain & Top-Speed Calibration / 动力系统与真实极速标定
- **4-Stage In-Game Power Map (`Setup → ELECTRONICS → MGU-K Delivery`, also live-switchable on-track via MGU-K hotkey)**:
  - **`40kW`**: `220.8 N·m` peak torque, `~35.5–35.9 kW` wheel power after drivetrain losses.
  - **`60kW`**: `220.8 N·m` peak torque, `~53.3–53.8 kW` wheel power after drivetrain losses.
  - **`80kW`** (FSEC Rules): `220.8 N·m` peak torque, `72.0 kW` wheel power (`80 kW` DC competition limit).
  - **`124kW`** (Unrestricted EMRAX 228 — Default): `220.8 N·m` sustained up to `~4,800 rpm`, delivering **`110.1–110.4 kW` (`149 whp`)** at the wheels after speed-dependent drivetrain efficiency (`90.2% → 88.8%` accounting for inverter/motor loss + helical gear oil-churning & bearing windage at high RPM).
- **Real Aero / Rolling-Drag Top Speed & Selectable Final Drive (`Setup → GEARS → Final Gear Ratio`)**:
  - Recalibrated high-speed equilibrium including ride-height-compressed Venturi aero drag (`CL·A = 4.60 m²`, effective squat `CD·A = 1.539 m²`) and downforce-loaded Hoosier R20 rolling resistance (`Fz ≈ 9,050 N`), yielding a realistic **`172 km/h`** drag-limited top speed at `~6,352 rpm`.
  - Default final drive updated from `4.000:1` to **`2.833:1` (`51/18`, `175.7 km/h` @ `6,500 rpm`)** for optimal match to `124 kW` equilibrium without over-gearing.
  - Added 4 selectable final drive ratios in Setup (`final.rto`): **`2.83 (51/18)`**, **`3.16 (60/19)`**, **`3.56 (64/18)`**, and **`4.00 (64/16)`**.

### Expanded In-Game Setup Controls / 扩展车库调校项
- **Spring Preload / Pushrod Length (`SUSPENSIONS`)**: Independent 4-corner `ROD_LENGTH_LF/RF/LR/RR` (`5–32 mm`, step `1 mm`, centered safely around `18 mm`).
- **Alignment (`ALIGNMENT`)**:
  - Widened camber range `CAMBER_LF/RF/LR/RR` to **`-4.5° ~ +0.5°`** (`0.1°` step).
  - Enabled 4-corner toe adjustment `TOE_OUT_LF/RF/LR/RR` (`-15 ~ +15`, `SHOW_CLICKS=0`), kinematically verified finite across full steering lock.
- **Drexler LSD (`DRIVETRAIN`)**: Full `0–100%` `Power` & `Coast` lock ranges (`2%` step) and `0–60 N·m` `Preload` (`1 N·m` step).

### Full-Speed EV Sound Upgrade / 全速段变频电机声浪
- Fixed the legacy `4.000:1` axle-RPM clamp in `extension/e18_drive.lua` that previously froze pitch above `~100–120 km/h`.
- Rebuilt the synthesizer to follow true EMRAX 228 shaft RPM across any selected final drive ratio (`0 → 180+ km/h` strictly monotonic pitch rise).
- Upgraded to a **5-layer EV sound engine**: low-frequency helical gear housing rumble tapers smoothly above `95 km/h` while a new upper-harmonic PMSM high-RPM whine layer (`whine_hi`) crescendos and dominates at high speed (`100–175 km/h`).
- **3D Spatial Soundfield & Replay Audio Fix**: Linked all 3D audio emitters directly to the car transform & velocity (`v:linkTo(car.index)`, `useOcclusion=true`), added realistic outdoor distance rolloff + far-field silence cutoff (`155 m`) + distance-driven FMOD `LowPass` air-absorption filtering (`18 kHz → 700 Hz`), rebuilt throttle-load dynamics (~`16 dB` lift-off contrast instead of flat coast screaming), and added replay-safe hybrid throttle tracking + pause/slow-mo handling (`sim.replayPlaybackRate`).

### Tyre Model Alignment (HUR 2023C TTC) / 轮胎物理模型对齐（湖南大学 HUR 2023C）
- Unified tyre physics verbatim with Hunan University FSEC (**`hur_hur2023c`**):
  - **Dual Selectable Compounds**: **`Hoosier 43075 R20`** (default) + **`Hoosier 43075 LC0`**.
  - **Matched Parameters & LUTs**: `DY0 = 1.7804`, `DX0 = 1.6544`, `FZ0 = 667 N`, `PRESSURE_STATIC = 6 psi`, `PRESSURE_IDEAL = 8 psi`, and all 10 TTC/thermal/wear/camber LUTs (`DCamber_*`, `DX_Curve_*`, `DY_Curve_*`, `*_perfcurve`, `*_wearcurve`).
  - **Setup Pressure Range**: Updated `setup.ini` `PRESSURE_LF/RF/LR/RR` to **`5–16 psi`**.

### High-Output Front-Wing Lighting & Live 4-Color Switching / 前翼高亮度照明与四色实时切换
- Upgraded the left & right front-wing side lamps (`[LIGHT_HEADLIGHT_1]`, `MIRROR=0.668`) from dim `2.1 m` accent LEDs to full **high-output auxiliary headlights** (`135 m` range, `48` intensity, `74°` spot + `128°` wide foreground fill) paired with the center main headlight (`158 m / 54`).
- Added **`extension/e18_lights.lua`** using CSP's native **`ac.accessCarLight('LIGHT_HEADLIGHTS')` & `ac.accessCarLight('LIGHT_HEADLIGHT_1')`** API + `SceneReference:setMaterialProperty('ksEmissive', ...)` with neutral smoked lens diffuse texture (eliminating `E18GlassBlue` color tinting).
- **In-Game Controls**:
  - **`L` key**: Turn all 3 front-wing lights & road beams ON/OFF.
  - **All Extras OFF (Default)**: Normal White (`6000K` Motorsport LED)
  - **`Extra A`**: GT3 Endurance Selective Yellow Fog (`2800K`)
  - **`Extra B`**: Ice / Xenon Blue (`10000K`)
  - **`Extra C`**: Racing Emerald Green

---

## [`v0.10.7X-Ultra`] — 2026-12-15

### Initial Public Release / 初始公开版本
- Standalone next-gen experimental FSEC development car (`content/cars/fsec_e18x_ultra/`) iterated from `E18_Vespera (107C)`.
- Preserved `1,580 mm` wheelbase, `1,250 / 1,230 mm` tracks, and EMRAX 228 `80 kW` (`72 kW` wheel) baseline.
- Target `195 kg` curb weight (`260 kg` w/ driver, `264 mm` CG height), next-gen 3D suspension kinematics (`RC 33.2 / 47.8 mm`, `-49.4 / -47.1 deg/m` camber gain, `5.80°` caster > `5.50°` KPI, `75.6%` pro-Ackermann), decoupled `29 / 34 N/mm` wheel rates + dual blade ARBs (`24k / 4k`), Venturi aero (`CL·A = 4.60 m²`, `CD·A = 1.48 m²`), and Calspan TTC **Hoosier 43075 R20** on `10×8J` rims.
- Multi-livery Content Manager package featuring **Nottingham Green & Deep Gold** (`18_keyshot`, default), **Classic UNNC Blue** (`18_classic_blue`), **Sakura Pink `#FA699E / #FF9FC7`** (`18_sakura_pink`), and **Gulf Racing `#85C4E8 / #FF671F`** (`18_gulf_racing`).
- Multi-channel daylight-calibrated roll-hoop TSAL (`N` = steady pure green, `D/R` = 5 Hz red strobe), live steering-wheel digital dash, Studio PBR suspension/drivetrain shaders, and `CDD'S STUDIO` creator watermarks.
