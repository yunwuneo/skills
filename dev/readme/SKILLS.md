---
name: readme-polish
description: >-
  End-to-end workflow for writing or polishing a high-conversion, accurate,
  visually appealing GitHub README.md with clean, up-to-date product screenshots.
  Use when asked to improve, rewrite, or beautify a project's README, add
  screenshots/feature showcases, or restructure project documentation.
---

# README Polish & Visual Showcase Workflow

Follow this workflow to turn a technical repository README into a concise, trustworthy, visually compelling GitHub landing page without sacrificing accuracy or compliance.

---

## Core Principles

1. **100% Codebase-Grounded**: Every version number, protocol, platform capability, and release filename must be verified against source code and CI workflows. Explicitly state known limitations (e.g., parsed-only or skipped features) instead of overclaiming.
2. **Respect Compliance & Disclaimers**: Never delete, soften, or bury existing legal disclaimers, trademark notices, or `> [!WARNING]` blocks. If a top-of-file notice exists (or the user specifies one), place all Hero copy, badges, navigation links, and screenshots strictly **after** it.
3. **Visual Hierarchy Over Walls of Text**: Lead with a one-sentence positioning statement, restrained flat badges (3–5 max), an adaptive Hero screenshot, scannable feature tables, and structured galleries. Move verbose build/dev/testing instructions into `<details>` blocks.
4. **Zero Leakage**: Never expose internal update domains, private endpoints, tokens, real proxy/server credentials, or personal paths in either README text or screenshots.

---

## 5-Step Execution Procedure

### Step 1: Inventory Codebase & Assets (Read-Only)

Before drafting any copy, inspect the repository to establish ground truth:
- **Version & Release Artifacts**: Check `package.json`, `Cargo.toml`, `build.gradle*`, `tauri.conf.json`, and `.github/workflows/` to confirm the unified version, public download URL (e.g. GitHub Releases), exact artifact filenames, and signing status.
- **User-Facing Features & Boundaries**: List actual pages/tabs, supported formats/protocols, and explicit limitations or disabled/unimplemented paths.
- **Existing Screenshots**: Check for outdated screenshots (wrong version, old navigation, error banners, synthetic placeholder data) and identify whether fresh captures are needed.

### Step 2: Design Information Architecture & Shot-List

Plan a clean, scannable section order (typically 5–6 screens total):
1. **Title + Required Top Notice** (if applicable — keep verbatim at line 1).
2. **Hero Block (`<div align="center">`)**:
   - One-sentence value proposition + concise tech-stack subtitle.
   - 3–5 unified `style=flat-square` badges (release, platform, core runtime, OS range, license).
   - Single-line anchor navigation (`核心特性 · 界面预览 · 下载安装 · ...`).
   - Adaptive Hero image using GitHub `<picture>` (`prefers-color-scheme: dark` / `light`) with matching data and layout across both themes.
3. **Core Highlights**: 2×2 or 3×2 compact HTML table — one bold title + one crisp sentence per cell.
4. **Visual Showcase (Screenshots)**:
   - **Desktop**: 2×2 HTML `<table>` (`width="50%" valign="top" align="center"`), unified theme, image + bold title + single-line `<sub>` caption.
   - **Mobile**: 1×3 HTML `<table>` (`width="33.3%" align="center" valign="top"`), fixed `width="250"` so portrait screenshots never flood the page.
5. **Download & Quick Start**: Compact platform/artifact table linking only to public releases, plus a `> [!NOTE]` for unsigned builds or first-run setup.
6. **Compatibility / Capability Matrix**: Concise GFM tables (e.g., supported syntax/protocols + limitations; cross-platform comparison).
7. **Development & Build (`<details>`)**: Fold source build steps, toolchain prerequisites, and smoke-test runbooks into separate `<details>` panels.
8. **Footer Disclaimers / License**: Preserve existing legal/trademark sections verbatim.

### Step 3: Capture Clean, Authentic Screenshots (`docs/screenshots/`)

Never reuse stale or error-ridden screenshots. Capture fresh images without modifying production source code:
- **Zero-Defect Checklist**:
  - Dismiss onboarding/welcome modals via state/storage.
  - Ensure zero error/warning banners, zero update red dots, and healthy status indicators.
  - Display the exact current version number.
  - Use realistic, sanitized demo data (`*.example.com`, masked tokens like `Bearer ••••••••`).
- **Desktop Capture**:
  - Use the app's native default window aspect ratio (e.g. `1260×820` at `1.5×` scale).
  - For web/Tauri/Electron UIs, serve the built frontend locally and inject mocked IPC/state via headless browser CDP (`Page.addScriptToEvaluateOnNewDocument`) so production code stays untouched.
  - Keep dark & light Hero shots identical in data and expanded state.
- **Mobile Capture**:
  - Use an emulator/simulator in unified theme (all dark or all light — never mix).
  - Pre-grant runtime permissions to hide permission banners; enable clean status bar demo mode (`10:00`, full battery/signal, no stray notifications) and restore it afterward.
  - Downscale portrait PNGs to ~`540px` wide (2× Retina for `width="250"`) to keep repo size lean (~100–250 KB per image).
- **Cleanup**: Stop all temporary servers/browsers and remove temporary scripts so only `docs/screenshots/*.png` remain.

### Step 4: Write & Format `README.md`

Ensure clean rendering on GitHub (GFM):
- **Inside `<details>`**: Always leave a blank line after `</summary>`, before/after fenced code blocks, and before `</details>` so GitHub renders Markdown inside the collapsible block.
- **Inside HTML blocks (`<div>`, `<table>`)**: Avoid blank lines inside raw HTML blocks; keep all tags balanced.
- **Shields.io Badges**: Escape literal hyphens as `--` (e.g. `sing--box`, `API%2026--35`).
- **Relative Paths**: Reference screenshots as `./docs/screenshots/<name>.png` and sibling docs as `./ARCHITECTURE.md`.
- **Internal Anchors**: Verify GitHub slug rules (punctuation like `/` and `&` removed; spaces converted to `-`, preserving `--` where separators stood).

### Step 5: Independent Verification Checklist

Before finishing or committing, verify every item:
- [ ] Top and bottom legal/disclaimer blocks are untouched and in the required position.
- [ ] All screenshots visually inspected — crisp, accurate version, no error banners, no secrets.
- [ ] Every `./docs/screenshots/*.png` and relative doc link resolves to an existing file; no orphaned images.
- [ ] All HTML tags balanced, GFM table column counts consistent, `<details>` blank lines present, internal anchors valid.
- [ ] Zero internal URLs, tokens, or unverified/overclaimed features.
- [ ] `git status` shows only `README.md` and `docs/screenshots/*.png` (no stray scripts or unintended source edits).

