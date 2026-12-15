<div align="center">

# UNNC Speeduck · E18X Vespera Ultra (`0.10.7X-Ultra`)

**Assetto Corsa 纯电大学生方程式赛车模组 · FSEC 下一代实验车体 (`fsec_e18x_ultra`)**

[![Release](https://img.shields.io/github/v/release/hahaNewman/FSEC-E18X-Ultra-AC?label=Latest%20Release&color=00A8B5)](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Assetto Corsa](https://img.shields.io/badge/Assetto%20Corsa-CSP%20Recommended-orange.svg)](#安装指南--installation)

<p>
  <a href="https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip">直接下载车包</a> •
  <a href="#-核心工程亮点--engineering-highlights">工程亮点</a> •
  <a href="#-车辆规格速览--specifications">规格速览</a> •
  <a href="#-视觉展示与涂装--gallery">图集与涂装</a> •
  <a href="#-安装指南--installation">安装指南</a> •
  <a href="https://github.com/hahaNewman/FSEC-Luogang-2026-AC">配套 FSEC 骆岗赛道仓库</a>
</p>

<img src="assets/images/car_3q_front.jpg" alt="UNNC Speeduck E18X Vespera Ultra 3/4 Front" width="92%" />

</div>

---

## 📦 下载安装包 / Download

由于完整 Content Manager 安装包超过 GitHub 单文件 100 MB 的 Git 推送限制，车包压缩文件托管在本仓库的 **[GitHub Releases](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)** 中：

| 模组包 | 文件名 | 版本 | 车辆目录 ID | 大小 | 下载 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **E18X Vespera Ultra** | `E18X_Vespera_Ultra_CM.zip` | `0.10.7X-Ultra` | `fsec_e18x_ultra` | ~131.3 MB | [直接下载 ZIP](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip) |

> 🏁 **配套赛道模组**：赛道已拆分至独立开源仓库 **[FSEC 2026 合肥骆岗公园赛道 (`v6.6 Slalom 16`)](https://github.com/hahaNewman/FSEC-Luogang-2026-AC)**，推荐搭配测试。
>
> **开源说明**：压缩包内部保留了早期内部测试阶段的原始 `00_版权声明与免责条款_LICENSE.txt` 文件（为保持原包校验一致未做二次重打包）。本项目现由作者在本仓库以 **MIT License** 正式开源发布，欢迎 Formula Student 车队与 Assetto Corsa 玩家下载体验、学习与交流。

---

## 🏎️ 核心工程亮点 / Engineering Highlights

**`E18X_Vespera_Ultra`（目录 ID：`fsec_e18x_ultra`）** 是基于宁波诺丁汉大学 **UNNC Speeduck** 车队 `E18_Vespera (107C)` 演进的下一代 FSEC 试验性纯电方程式赛车模组。它采用独立车体目录 ID，可与原版 `fsec_e18` 并存安装、互不覆盖，方便同场 AI 与圈速对比测试。

<div align="center">
  <img src="assets/images/render_side.jpg" alt="Studio Render Side" width="49%" />
  <img src="assets/images/render_front.jpg" alt="Studio Render Front" width="49%" />
</div>

1. **超轻量化车架与低重心总布置**
   - 保持轴距 `1,580 mm`、前轮距 `1,250 mm`、后轮距 `1,230 mm` 不变。
   - 4130 钢管桁架全空力布局整备质量优化至 **`195 kg`**（含 65 kg 车手共 `260 kg`），质心高度降至 **`264 mm`**，单角簧下质量降至前 `6.8 kg` / 后 `7.4 kg`。
2. **EMRAX 228 电驱与 FSEC 专属减速比**
   - 保留 EMRAX 228 电机扭矩（`220.8 N·m` 轴峰）与功率包络（`72 kW` 轮上 / `80 kW` 赛规上限）。
   - 主减速比由 `3.158` 优化至 **`4.000`**（理论极速约 `124.5 km/h`，贴合 FSEC 赛道特性，低速弯出弯推力提升约 `+26.7%`）。
   - 配非对称 Drexler LSD（默认 Power `44%` / Coast `8%` / Preload `5 N·m`）。
3. **新一代三维悬架运动学与柔顺解耦**
   - 前/后侧倾中心收敛至 `33.2 mm` / `47.8 mm`，外倾增益 `-49.4` / `-47.1 deg/m`。
   - 主销后倾角 `5.80°` > 内倾角 `5.50°` 实现转向负外倾增益，正阿克曼率 `75.6%`，内置约 `18%` 抗点头与 `16%` 抗蹲，全行程跳动前束变化 `< 0.05°`。
   - 轮心线刚度 `29 / 34 N/mm`（偏频约 `3.25 Hz`），配合前后双刀片可调防倾杆（默认 `24,000 / 4,000 N/m`），`TLLTD_front = 51.3%`。
4. **高升阻比地面效应空力套件与 R20 超软胎**
   - 文丘里底板车高敏感曲线与前/后下压力平衡（`45.5%` 前下压力）：`CL·A = 4.60 m²`、`CD·A = 1.48 m²`（升阻比 `L/D = 3.11`）。
   - 匹配 Calspan TTC **Hoosier 43075 16.0x7.5-10 R20** 超软配方轮胎与 `10x8J` 碳纤轮辋（`DY0 = 1.80`、`DX0 = 1.75`，`38–74°C` 快热工作窗口）。
5. **沉浸式细节与 CSP 扩展功能**
   - 方向盘实时数显仪表（D/N/R、转速条、车速、差速锁止率、制动偏置、ABS/TC 踏板提示）。
   - 3 Hz 防滚架红绿警示频闪灯（TSAL）、夜间车灯与路面投光。
   - 多层独立生成电机与斜齿啮合声浪，支持 75 m 起步与直线制动日志复核。

<div align="center">
  <img src="assets/images/car_3q_rear.jpg" alt="E18X Rear Detail" width="49%" />
  <img src="assets/images/render_top.jpg" alt="E18X Top View" width="49%" />
</div>

---

## 📊 车辆规格速览 / Specifications

| 项目 | 参数 |
| :--- | :--- |
| **车辆目录 ID** | `fsec_e18x_ultra` |
| **整备质量 / 含车手质量** | `195 kg` / `260 kg` |
| **质心高度** | `264 mm` |
| **轴距 / 前后轮距** | `1,580 mm` / `1,250 mm` (F) · `1,230 mm` (R) |
| **电机与传动** | EMRAX 228 (`220.8 N·m`, `96.6 bhp` / `72 kW` wheel), `4.00:1` 主减速比 |
| **推重比 / 0–75 m 估算** | `2.02 kg/hp` / `3.80 s` |
| **空气动力学** | `CL·A = 4.60 m²`, `CD·A = 1.48 m²` (`L/D = 3.11`) |
| **轮胎规格** | Hoosier 43075 `16.0x7.5-10 R20` (`10x8J` 碳纤轮辋) |

---

## 🎨 视觉展示与涂装 / Gallery

车包内置多套精致涂装，可在 Content Manager 中自由切换：

| `18_classic_blue` | `18_electric` |
| :---: | :---: |
| <img src="assets/images/skin_classic_blue.jpg" alt="Classic Blue" width="100%" /> | <img src="assets/images/skin_electric.jpg" alt="Electric Green" width="100%" /> |
| **`18_gulf_racing`** | **`18_sakura_pink`** |
| <img src="assets/images/skin_gulf_racing.jpg" alt="Gulf Racing" width="100%" /> | <img src="assets/images/skin_sakura_pink.jpg" alt="Sakura Pink" width="100%" /> |

<div align="center">
  <img src="assets/images/car_side_profile.jpg" alt="Side Profile" width="92%" />
  <br /><br />
  <img src="assets/images/team_luogang_2026.jpg" alt="UNNC Speeduck FSEC 2026 Team" width="92%" />
  <p><em>UNNC Speeduck · 2026 中国大学生电动方程式大赛（FSEC）</em></p>
</div>

---

## 🛠️ 安装指南 / Installation

1. 前往 **[GitHub Releases](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/latest)** 下载 [`E18X_Vespera_Ultra_CM.zip`](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC/releases/download/v0.10.7X-Ultra/E18X_Vespera_Ultra_CM.zip)。
2. **安装方式（二选一）**：
   - **Content Manager（推荐）**：直接将 `.zip` 拖入 Content Manager 窗口并点击安装即可。
   - **手动安装**：将压缩包内的 `content/` 文件夹解压并合并至 Assetto Corsa 游戏根目录（例如 `...\steamapps\common\assettocorsa\`）。
3. **推荐环境配置（Custom Shaders Patch）**：
   - 建议安装最新版 **CSP（已按 `0.3.2-preview2` 接口测试）**。
   - 开启 **CSP 扩展物理（Extended Physics）**、**车辆脚本（Car Scripts）** 与 **Lighting FX**，以完整体验 3 Hz 警示频闪灯、方向盘实时仪表及车灯投光效果。
4. **调校提示**：
   - 首次进站建议先加载默认调校（Default Setup），避免继承旧版配置。
   - 详细工程与调试说明可查阅 [`docs/E18_Readme_CN.txt`](docs/E18_Readme_CN.txt)。

---

## 📂 仓库结构 / Repository Structure

```text
FSEC-E18X-Ultra-AC/
├── assets/
│   └── images/                  # 棚拍渲染图、车库预览图、多套涂装及车队合影
├── docs/
│   ├── E18_Readme_CN.txt        # 赛车详细物理标定与更新日志
│   └── ui_car.json              # E18X Vespera Ultra 车辆元数据
├── LICENSE                      # MIT License
└── README.md
```

---

## 致谢与许可 / Credits & License

- **车辆建模、物理标定与涂装设计**：UNNC Speeduck / CDD'S STUDIO（[`hahaNewman`](https://github.com/hahaNewman)）
- **开源协议**：本仓库文档、配置及公开发布资源采用 [MIT License](LICENSE) 开源。
