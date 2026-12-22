# Antigravity — Obsidian Theme (Light & Dark)

> A clean, modern Obsidian theme (`Prismatic Aura` Light + `Dark Prismatic Pixel` Dark) built around the **90-8-2 Antigravity Spectrum** color system, with native **Style Settings** support for 4 variants.

[![License: MIT](https://img.shields.io/badge/License-MIT-1a63db.svg)](./LICENSE)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.5%2B-6f38c5.svg)](https://obsidian.md)
[![Style Settings](https://img.shields.io/badge/Style%20Settings-4%20Variants-177548.svg)](#style-settings-customization)
[![LINUX DO](https://img.shields.io/badge/LINUX%20DO-社区-f5a623?logo=discourse&logoColor=white)](https://linux.do)

![Antigravity Light and Dark overview](screenshot.png)

**Antigravity** pairs an ultra-clean neutral reading canvas (**90%**) with a subtle top-of-note aurora halo (**8%**, scrolls naturally with the document header) and high-purity six-step spectrum accents (**2%**) for syntax highlighting, callouts, active tabs, Mermaid diagrams, and Graph View.

- **100% Self-Contained & Offline-Safe**: Zero remote fonts, CDN calls, or external network assets (fully compliant with Obsidian Developer Policies).
- **Complete Light & Dark Token Parity**: 157/157 paired light/dark CSS tokens covering `--color-base-00..100` and `--color-*-rgb`, so core views and community plugins blend in seamlessly.
- **Unified Live Preview & Reading View**: Matching typography, rainbow H1 underline, blue-violet H2 pill bars, inset pill callout/blockquote accents (zero hooked corners), and dual-engine (CodeMirror 6 + Prism.js) six-step syntax highlighting.
- **Built-in Style Settings Support**: Switch between **Spectrum / Ice / Warm / Pixel** variants and toggle visual accents with one click.
- **Dark-Mode Safe PDF Export**: `@media print` overrides all color tokens to high-contrast light paper so dark notes never export with invisible white headings.

---

## Installation

### Option 1: Obsidian Community Themes (once listed)
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Antigravity** and click **Install and use**.

### Option 2: Manual Installation
1. Download `manifest.json` and `theme.css` from the [latest Release](https://github.com/XVSHIFU/antigravity-obsidian-theme/releases/latest).
2. Create a folder at `<YourVault>/.obsidian/themes/Antigravity/` and place both files inside.
3. Open **Settings → Appearance → Themes** and select **Antigravity**.

---

## Screenshots

### Dark Mode · 深空像素 (Dark Prismatic Pixel)

![Antigravity Dark Reading View](screenshots/dark-reading.png)

![Antigravity Dark Code Syntax](screenshots/dark-code.png)

![Antigravity Dark Callouts](screenshots/dark-callouts.png)

### Light Mode · 空气极光 (Prismatic Aura)

![Antigravity Light Reading View](screenshots/light-reading.png)

![Antigravity Light Mermaid](screenshots/light-mermaid.png)

![Antigravity Light Code Syntax](screenshots/light-code.png)

![Antigravity Light LaTeX Math](screenshots/light-math.png)

---

## Style Settings Customization

Install the community **Style Settings** plugin to unlock built-in toggles under **Antigravity Spectrum**:

- **Palette Variant**:
  - `Spectrum` (Default) — Full six-step prismatic spectrum
  - `Ice` — Focused blue & cyan minimal palette
  - `Warm` — Warm paper cream (`#fdfaf6`) / sunset prism accents
  - `Pixel` — Crisp 4px geometric terminal corners
- **Visual Toggles**:
  - Disable Top Aurora Glow
  - Disable Active Tab Spectrum Line
  - Disable H1 Spectrum Underline

---

## Color Palette (90-8-2 Ratio)

| Role | Light · Prismatic Aura | Dark · Dark Prismatic Pixel |
| :--- | :--- | :--- |
| Primary Canvas | `#fbfcfe` | `#0b0e14` |
| Sidebar / Ribbon | `#f3f5f9` | `#07090d` |
| Elevated Card / Code | `#ffffff` | `#11151f` |
| Primary Text | `#171a21` | `#e6ecf5` |
| Accent / Links | `#1a63db` | `#5ea2ff` |
| Keyword / Important | `#6f38c5` | `#c084fc` |
| String / Tip | `#177548` | `#34d399` |
| Number / Warning | `#b46900` | `#ffe047` |
| Tag / Danger | `#c72d28` | `#f04c8a` |
| Property / Type | `#136578` | `#22d3ee` |

---

## Typography

Prefers locally installed **Noto Sans / Noto Sans SC** for body & headings and **Maple Mono NF CN / Cascadia Code / JetBrains Mono** for code blocks, falling back gracefully to system fonts on Windows, macOS, and Linux with zero remote font loading.

---

## Related Projects

- Typora Theme: [XVSHIFU/antigravity-typora-theme](https://github.com/XVSHIFU/antigravity-typora-theme)
- Pebrel Terminal Themes: [XVSHIFU/pebrel-themes](https://github.com/XVSHIFU/pebrel-themes)

---

## 致谢 / Acknowledgements

感谢 [**LINUX DO**](https://linux.do) 社区的交流与反馈。

> LINUX DO 是一个真诚、友善、团结、专业的技术社区。*Where possible begins.*

---

## License & Disclaimer

- Released under the [MIT License](./LICENSE), Copyright © 2026 **XVSHIFU**.
- Inspired by the Prismatic Aura and Dark Pixel visual aesthetics of Google Antigravity. This is an independent community theme with no affiliation or endorsement by Google.
