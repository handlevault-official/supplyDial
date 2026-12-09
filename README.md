<div align="center">

# 📦 HandleVault · `supplydial`

**Double-wheel pacing and workflow dial for Supply Chain, Logistics & Warehousing**

Demand & Stock · Dispatch & Transit · Receiving & QC · Fulfillment Target

[![Open Live View](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-1d4ed8?style=for-the-badge&logo=github)](https://handlevault-official.github.io/supplyDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-b45309?style=for-the-badge)](./LICENSE)
[![Local-First](https://img.shields.io/badge/Storage-Local--First-166534?style=for-the-badge)](#-features)

<br />

<a href="https://handlevault-official.github.io/supplyDial/">
  <img src="assets/supplydial.svg" alt="HandleVault supplydial double-wheel pacing interface preview" width="100%" />
</a>

</div>

---

## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/supplyDial/](https://handlevault-official.github.io/supplyDial/)
- **Icon `152x152`:** [https://handlevault-official.github.io/supplyDial/icon-152.png](https://handlevault-official.github.io/supplyDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/supplyDial/icon-192.png](https://handlevault-official.github.io/supplyDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/supplyDial/icon-512.png](https://handlevault-official.github.io/supplyDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/supplyDial/manifest.json](https://handlevault-official.github.io/supplyDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## ✨ Features

- **Dual-Wheel Tactile Dial:**
  - **Outer Dial:** Drag smoothly (15° per day) or use `◀ -1 Day` / `+1 Day ▶` and the center `Tap +1` hub to shift your target anchor date.
  - **Inner Ring:** Drag the inner buffer ring or adjust the **Receiving, QC & Transit Buffer** slider (`-7d` to `+14d`) to flex milestone windows without moving the anchor.
- **4 Operational Modes & 8 Sub-Profiles:** Instant date checkpoint calculation across replenishment, linehaul/port transit, QC quarantine/put-away, and fulfillment waves.
- **One-Click Warehouse & Dispatch Brief:** Generates a formatted plain-text summary ready to paste into Slack, Teams, WMS notes, or dispatch emails.
- **Tactile Web Audio Tick:** Crisp synthesized mechanical tick sound on every dial detent (toggleable via `🔊 Tick` / `🔇 Muted`).
- **4 Surface Tones:** Switch between **Navy Ops**, **Slate Teal**, **Amber Ledger**, and **Forest Field** with persistent settings in `localStorage`.
- **Zero-Backend, Local-First:** All state persists locally in your browser (`handlevault_supplydial_v1`)—works completely offline with zero external dependencies.

---

## 🧭 Workflow Modes & Checkpoint Profiles

<p align="center">
  <img src="assets/modes-overview.svg" alt="Supplydial four operational modes and eight profiles overview" width="100%" />
</p>

| Mode | Sub-Profiles | Default Anchor | Checkpoints Computed |
| :--- | :--- | :--- | :--- |
| **01 Demand & Stock** | `14d Replenish` · `30d Peak` | Today `+7d` | Demand & Velocity · Stock & ROP Audit · Stock Lock & PO · Slot & Carrier Hold |
| **02 Dispatch & Transit** | `Domestic Lane` · `Freight / Port` | Today `+10d` | Dispatch Release · Mid-Transit Check · Arrival & Dock Prep · Transit Target |
| **03 Receiving & QC** | `Standard QC` · `Lot & Spec QC` | Today `+5d` | Unload & Blind Tally · QC & Variance Log · QC Buffer Close · Put-Away & Bins |
| **04 Fulfillment Target** | `Wave Pick & Pack` · `SLA Batch` | Today `+4d` | Wave & Commit · Pick, Pack & QA · Labels & Manifest · Fulfillment Target |

---

## 🎨 Surface Tones

<p align="center">
  <img src="assets/themes-preview.svg" alt="Supplydial four surface tone color themes" width="100%" />
</p>

---

## 🚀 Quick Start

### Option 1: Open Live on GitHub Pages
Open [https://handlevault-official.github.io/supplyDial/](https://handlevault-official.github.io/supplyDial/) in any modern browser and optionally install it as a Progressive Web App (PWA) via your browser's **Install / Add to Home Screen** menu.

### Option 2: Direct Local Browser Open
Because `index.html` is completely self-contained with zero runtime dependencies, clone or download this repository and double-click `index.html` to run it offline directly in your browser.

---

## 📁 Project Structure

```text
supplyDial/
├── .github/
│   ├── FUNDING.yml              # Ko-fi sponsorship link (handlevaultofficial)
│   └── workflows/
│       └── static.yml           # GitHub Actions Static HTML deployment workflow
├── assets/
│   ├── supplydial.svg           # Hero UI illustration
│   ├── modes-overview.svg       # Four operational modes diagram
│   └── themes-preview.svg       # Four surface tone themes swatch sheet
├── .nojekyll                    # Serves static files on GitHub Pages without Jekyll
├── icon-152.png                 # PWA touch icon (152x152)
├── icon-192.png                 # PWA home screen icon (192x192)
├── icon-512.png                 # PWA splash/maskable icon (512x512)
├── index.html                   # Self-contained supplyDial application
├── LICENSE                      # MIT License
├── manifest.json                # Web App Manifest configuration
└── README.md                    # Documentation & live preview links
☕ Support & License
Support HandleVault tools on Ko-fi
Licensed under the MIT License — Copyright © 2026 HandleVault.
