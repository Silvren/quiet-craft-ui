# Changelog

All notable changes to **`quiet-craft-ui`** are documented here.

## [2.0.0] — 2026-12-29

### Added
- **Floating Morphing Sidebar & Micro-Instrument Blueprint** (`references/floating-morph-sidebar.md`): GPU-decoupled `position: fixed` floating island (`236px ↔ 60px`), `0.0px` locked icon axis, fixed-width curtain-glide blur dissolve, single-DOM header + FLIP `layout="position"` footer glide, zero-lag shared spring tooltip with `<kbd>` shortcut badges, and domain-native micro-instruments (`LunarOrbitDial` + 13-stage constellation strip + `1ch` rolling odometer digits).
- **Time-Horizon Split Review Studio (`1000px`)** (`references/proportions-and-layouts.md`): Splits large-icon monthly calendars (`月历`: left full month + right sticky live detail) from annual macro views (`全年`: 5 KPIs + `15px` 52-week heatmap + side-by-side trend charts) so both fit 100% above the fold on desktop.
- **Dual-Theme Floating Island & Celestial Instrument Tokens** (`references/tokens-and-themes.md`): Independent Dark obsidian-matte + starlight-gold and Light warm-white + burnished honey-brass palettes.
- **Anti-AI Redlines 23–28** (`references/anti-ai-redlines.md`): Hard guardrails against flex-flow width reflow, unmount teleporting, generic 2px sidebar progress bars, vertical 52-week heatmaps, `<a>`/`<button>` padding axis drift, Chromium `<select>` double arrows, and `mode="wait"` lag.
- **GEO / LLM Discovery Packaging**: Added `llms.txt`, `llms-full.txt`, `AGENTS.md`, `README.md`, `README.zh-CN.md`, MIT `LICENSE`, and lightweight vector theme preview (`assets/theme-preview.svg`).

### Changed
- **Zero-Lag Motion Calibration** (`references/motion-and-interaction.md`): Upgraded shell/tap springs to $\zeta \approx 0.81\text{–}0.85$ (`380/30/0.9`, `520/34–36/0.85`), replaced `mode="wait"` pauses on route transitions and theme icons with Frame-0 mounts and `mode="popLayout"` simultaneous cross-rotation, and added GPU `scaleX`/`pathLength` progress + press-and-hold steppers.
- **Search & Keyboard Ergonomics**: Added `requestAnimationFrame` `/` stray-slash guard, two-stage `<input type="search">` `Escape` clear→blur→`#main-content` handoff, 4×3 picker arrow-key grid navigation, and sidebar roving focus (`↑/↓/Home/End`).
- **QA & Release Checklist** (`references/cold-start-and-qa.md`): Added collapsed-rail `< 0.5px` icon axis verification, above-the-fold bottom-edge fit checks, `<select>` single-chevron verification, and ECS static `data/` preservation + CRLF-safe SSH deploy rules.

## [1.0.0] — 2026-12-28

### Added
- Initial 6-phase cold-start-to-ship UI design system distilled from Moon Diary Dark (`#121212`), Notion Paper Light (`#F9F8F6`), Things 3, Linear, and Bear.
- Core tokens, viewport proportion matrix (`380 / 720 / 800 / 860 / 1040px`), 22 anti-AI visual & CSS redlines, golden-ratio ambient micro-gestures, Chinese IME-safe keyboard guards, 4-viewport QA matrix, and `resources/moons-v4.json`.
