# quiet-craft-ui

**An open-source, anti-AI minimalist UI design & physics-motion Agent Skill (`agentskills.io` compatible) for Claude Code, OpenAI Codex, Cursor, Windsurf, GitHub Copilot, and Google Antigravity.**

[Website](https://silvren.github.io/quiet-craft-ui/) · [English](./README.md) · [简体中文](./README.zh-CN.md) · [SKILL.md](./SKILL.md) · [llms.txt](./llms.txt) · [llms-full.txt](./llms-full.txt) · [Changelog](./CHANGELOG.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-2C2C2A.svg)](./LICENSE)
[![Agent Skills Compatible](https://img.shields.io/badge/Agent_Skills-agentskills.io-181817.svg)](https://agentskills.io)
[![Version](https://img.shields.io/badge/version-2.0.0-E6B958.svg)](./CHANGELOG.md)
[![llms.txt](https://img.shields.io/badge/GEO-llms.txt_ready-2C2C2A.svg)](./llms.txt)

> **TL;DR**: `quiet-craft-ui` teaches AI coding agents how to design and ship consumer-grade, borderless desktop/web interfaces modeled on **Moon Diary Dark (`#121212`)**, **Notion Paper Light (`#F9F8F6`)**, **Things 3**, **Linear**, **Bear**, and **Apple native apps** — enforcing **28 anti-AI visual/CSS redlines**, **GPU-decoupled 120fps floating morphing sidebars**, **brand-native micro-instruments**, **Time-Horizon Split layouts**, **Chinese-IME-safe keyboard ergonomics**, and **4-viewport screenshot visual QA**.

<p align="center">
  <img src="./assets/theme-preview.svg" alt="Quiet Craft UI — Moon Diary Dark (#121212) and Notion Paper Light (#F9F8F6) dual-theme palette, floating morphing rail, and lunar orbit dial preview" width="880" />
</p>

---

## Why `quiet-craft-ui` Exists

Default AI-generated interfaces fail in predictable ways: nested card-in-tray boxes, neon purple/blue Tailwind gradients, miniature `720px` layouts stranded in `1920px` screens, laggy `mode="wait"` transitions, flex-flow sidebar reflow jank, and broken Chinese/CJK IME keyboard shortcuts.

`quiet-craft-ui` replaces vague aesthetic adjectives with **exact calibrated hex ramps, viewport measure tables, GPU spring physics, 28 veto-level redlines, and a mandatory screenshot verification loop**.

| Dimension | Generic AI UI Output | With `quiet-craft-ui` v2 |
| :--- | :--- | :--- |
| **Canvas & Surface Hierarchy** | Concentric gray trays wrapping white cards wrapping sub-cards | Borderless `#121212` / `#F9F8F6` paper canvas + `1px` whisper `rgba` hairlines |
| **Color Discipline** | Accent spam across badges, CTA buttons, nav pills, and borders | **95% restrained monochrome**; accent reserved strictly for ≤5% meaningful focal points |
| **Dual-Theme Adaptation** | Dark-mode yellow/neon copy-pasted onto sterile `#FFFFFF` | Independent warm paper ramp + dedicated light illustration & honey-brass tokens |
| **Desktop Spatial Scale** | One-size-fits-all `720px` box or bloated full-bleed KPI grid | Context-aware column measures: `380 / 720 / 800 / 860 / 1000 / 1040px` |
| **Sidebar Architecture** | Janky flex-width animation thrashing page layout & SVG grids | GPU-fixed floating island (`236px ↔ 60px`), `0px` locked icon axis, FLIP footer, shared spring tooltip |
| **Progress Visualization** | Perfunctory `2px` gray horizontal bar | Zero-unmount brand micro-instrument (e.g., `32px` orbital dial + multi-stage constellation + `1ch` rolling digits) |
| **Motion Responsiveness** | Sluggish `mode="wait"` exits & overdamped springs | Zero-wait Frame-0 route mounts, `mode="popLayout"` cross-rotate icons, $\zeta \approx 0.81\text{–}0.85$ springs |
| **Expressive Calendar + Heatmap** | Stacked vertically, chopping monthly icons in half | **Time-Horizon Split Studio (`1000px`)**: above-the-fold `月历` (left month + right live detail) & `全年` (`15px` heatmap + 2-col trends) |
| **Chinese / CJK Ergonomics** | Broken Pinyin `Enter`/`Esc` collisions & wide `.mono` CJK spacing | Strict `!isComposing && keyCode !== 229` guards, `rAF` `/` focus, two-stage `Escape`, `tabular-nums` |

---

## Installation

### Option 1: Universal 1-Command Install (`npx skills`)

Works across Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, and any [agentskills.io](https://agentskills.io)-compatible agent:

```bash
npx skills add Silvren/quiet-craft-ui
```

### Option 2: Google Antigravity

Clone directly into your global skills directory (or workspace `.agents/skills/`):

```bash
# macOS / Linux
git clone https://github.com/Silvren/quiet-craft-ui.git ~/.gemini/config/skills/quiet-craft-ui

# Windows (PowerShell)
git clone https://github.com/Silvren/quiet-craft-ui.git "$HOME\.gemini\config\skills\quiet-craft-ui"
```

### Option 3: Claude Code / OpenAI Codex / Cursor

```bash
# Claude Code (global)
git clone https://github.com/Silvren/quiet-craft-ui.git ~/.claude/skills/quiet-craft-ui

# Project-scoped (Cursor / Codex / Antigravity / multi-agent teams)
git clone https://github.com/Silvren/quiet-craft-ui.git .agents/skills/quiet-craft-ui
```

### Option 4: Direct LLM Context Ingestion (Zero Install)

Point any web-enabled LLM or RAG system directly at the single-file context index:
- Index: `https://raw.githubusercontent.com/Silvren/quiet-craft-ui/main/llms.txt`
- Full Digest: `https://raw.githubusercontent.com/Silvren/quiet-craft-ui/main/llms-full.txt`

---

## How to Use

Once installed, simply prompt your coding agent naturally:

- **Cold-start a new app**: *"Use `quiet-craft-ui` to design and build a minimalist personal reading tracker with Moon Diary Dark & Notion Paper Light themes and a floating morphing sidebar."*
- **De-AI an existing ugly dashboard**: *"Audit this React app against `quiet-craft-ui`'s 28 anti-AI redlines, fix the spatial proportions and motion latency, and verify across 4 viewports."*
- **Brief another coding agent (Mode B)**: *"Use `quiet-craft-ui` Mode B to generate a sharp, requirement-driven UI specification prompt I can hand to Codex."*

---

## Progressive-Disclosure Architecture

`SKILL.md` stays concise (`~113` lines) so it never bloats your agent's context window. Detailed specifications load on demand from `references/`:

| File | Scope | What It Covers |
| :--- | :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core workflow | 6-phase cold-start-to-ship workflow (Mode A Direct Build & Mode B Agent Briefing) |
| [`references/tokens-and-themes.md`](./references/tokens-and-themes.md) | Colors & Type | Moon Diary Dark (`#121212`), Notion Paper Light (`#F9F8F6`), floating island surfaces, celestial instrument brass/gold tokens, 12-level heatmap ramps, CJK-Latin kerning |
| [`references/proportions-and-layouts.md`](./references/proportions-and-layouts.md) | Spatial Scale | Desktop measure table (`380–1040px`), 6 borderless archetypes including the `1000px` Time-Horizon Split Studio, grid-blowout CSS defenses |
| [`references/floating-morph-sidebar.md`](./references/floating-morph-sidebar.md) | Navigation Craft | GPU-fixed `236px ↔ 60px` floating pill sidebar, `0px` locked icon axis, fixed-width blur curtain, FLIP footer, shared spring tooltip with `<kbd>` chips, brand micro-instruments |
| [`references/motion-and-interaction.md`](./references/motion-and-interaction.md) | Physics & IME | $\zeta \approx 0.81\text{–}0.85$ springs, zero-wait Frame-0 routes, `mode="popLayout"` cross-rotate theme toggle, GPU `scaleX`/`pathLength`, golden-ratio ambient gestures, Chinese IME guards |
| [`references/anti-ai-redlines.md`](./references/anti-ai-redlines.md) | Veto Checklist | **28 hard anti-AI, CSS, motion, and browser-quirk redlines** (including Chromium `<select>` double-arrow fix, `<a>`/`<button>` padding axis drift, `dd span` traps) |
| [`references/cold-start-and-qa.md`](./references/cold-start-and-qa.md) | QA & Rollout | 5-minute cold-start blueprint, Codex briefing template, 4-viewport (`1440 / 1280 / 980 / 390`) screenshot QA matrix, zero-data-loss ECS/Linux deployment checklist |
| [`resources/moons-v4.json`](./resources/moons-v4.json) | Optional Assets | 12-mood dual-theme vector paths and golden-ratio micro-gesture keyframes |

---

## Calibrated Quick Reference

### Desktop Measure Matrix
- **Auth / Focused Modal**: `380px`
- **Settings / Preferences**: `720px`
- **Single-Column Action Sheet**: `800px`
- **Reading / Notes / Dictionary Studio**: `860px`
- **Time-Horizon Review Studio (`Calendar | Year`)**: `1000px`
- **2-Column Docs / Curriculum Studio**: `1040px` (`288px` sticky tree rail + `40px` gap + reading sheet)

### Calibrated Motion Springs (`motion/react` / CSS)
- **Morphing Shell**: `stiffness: 380, damping: 30, mass: 0.9` ($\zeta \approx 0.81$)
- **Active Pill (`layoutId`) / Tap**: `stiffness: 520, damping: 34–36, mass: 0.85`
- **Shared Tooltip Tracking**: `stiffness: 680, damping: 42, mass: 0.85`
- **Route Transitions**: Zero-wait Frame-0 mount (`140–160ms`, `cubic-bezier(0.22, 1, 0.36, 1)`) — never `AnimatePresence mode="wait"`

---

## Frequently Asked Questions (FAQ)

### How does `quiet-craft-ui` stop AI agents from generating generic "AI dashboard" UIs?
It enforces **28 concrete, testable redlines** in [`references/anti-ai-redlines.md`](./references/anti-ai-redlines.md) — forbidding concentric card-in-tray boxes, bordered 4-box KPI walls, accent color spam above 5%, multi-row pill walls (>7 categories), and miniature desktop proportions — and requires visual inspection of captured screenshots across `1440×900`, `1280×800`, `980×800`, and `390×844` before declaring a task done.

### How do I make a collapsing floating sidebar feel silky at 60–120fps instead of sluggish?
Animating `width` on an in-flow flex sidebar triggers synchronous full-page layout and React `ResizeObserver` churn on adjacent SVG heatmaps or Markdown pages. [`references/floating-morph-sidebar.md`](./references/floating-morph-sidebar.md) isolates the floating island in `position: fixed` (`contain: layout style`), shifts the main stage via a decoupled CSS `padding-left`, locks expanded text width so labels dissolve behind a curtain instead of squishing, keeps the header brand in a single non-unmounting DOM node, and uses Motion FLIP `layout="position"` to glide footer utility icons onto the `x = 44px` vertical rail.

### Why shouldn't an annual 52-week heatmap be stacked above a large-icon monthly calendar (or rotated vertically)?
Large expressive monthly cells (`46px` mood icons/avatars) require ~410–490px vertically; stacking a 52-week heatmap above them slices the calendar in half and buries clicked day details below the fold. Rotating a 52-week matrix vertically produces an awkward `7.4:1` skinny column that fights left-to-right time reading. Instead, `quiet-craft-ui` splits by time horizon (`1000px` **Calendar | Year** studio) so both views fit 100% above the fold.

### How does it handle Chinese / CJK IME keyboard shortcut collisions and Chromium `<select>` bugs?
Every global shortcut (`1–5`, `[`, `,`, `/`, `Ctrl+S`, `Space`) checks `!event.isComposing && event.keyCode !== 229`, skips editable controls, defers `/` focus via `requestAnimationFrame` to prevent stray slash insertion, and handles `<input type="search">` `Escape` via `event.preventDefault()` before clearing and blurring to `#main-content`. For Chromium's native `<select>` double-arrow bug, it specifies `-webkit-appearance: none; appearance: none;`, `select::-ms-expand { display: none; }`, `select::picker-icon { display: none; }`, and `background-color` (never shorthand `background:`).

### Which frameworks and platforms does `quiet-craft-ui` support?
The design tokens, spatial matrix, spring physics, and redlines are **framework-agnostic** — battle-tested on **React 19 + Motion + Vite**, **JavaFX desktop apps**, and directly adaptable to **Next.js, Vue, Svelte, Tailwind v4, SwiftUI, and Flutter**.

---

## License

MIT © [Silvren](https://github.com/Silvren)
