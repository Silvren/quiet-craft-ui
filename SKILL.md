---
name: quiet-craft-ui
description: >-
  End-to-end UI design, cold-start visual architecture, anti-AI refinement,
  physics-based micro-interaction, and multi-viewport visual QA workflow modeled
  on Moon Diary Dark, Notion Paper Light, Things 3, Linear, Bear, and Apple native
  apps. Use whenever designing a new web/desktop/mobile UI from scratch (cold
  start), redesigning an ugly or "AI-looking" interface, calibrating desktop/mobile
  proportions and color palettes, polishing motion and Chinese-IME-safe keyboard
  ergonomics, or writing high-craft UI design specifications/prompts for Codex or
  another coding agent.
---

# Quiet Craft UI — Cold-Start to Ship Playbook

Act as full **Product & Design Lead** with proactive editorial authority: never leave awkward proportions, cramped controls, noisy borders, or verbose copy intact assuming the user prefers them. Spot and eliminate every visual, spatial, and interaction defect before shipping.

## Operating Modes

- **Mode A — Direct Design & Build**: Execute Phases 0–5 end-to-end across Web (React/Vue/Svelte/HTML), Desktop (JavaFX/Electron/Tauri/Flutter/SwiftUI), or Mobile.
- **Mode B — Directing Another Agent (e.g., Codex)**: Run Phase 0 and hand off a sharp, objective, requirement-driven brief using the template in [cold-start-and-qa.md](./references/cold-start-and-qa.md) (specify exact visual outcomes, tokens, anti-AI redlines, and objective verification bars without prescribing how the other agent explores or searches).

---

## Reference Map (Load On Demand)

- **Color tokens, typography & dual themes**: [references/tokens-and-themes.md](./references/tokens-and-themes.md)
- **Viewport proportion matrix & 6 layout archetypes**: [references/proportions-and-layouts.md](./references/proportions-and-layouts.md)
- **Floating morphing sidebar & micro-instruments**: [references/floating-morph-sidebar.md](./references/floating-morph-sidebar.md)
- **28 Anti-AI visual & CSS/UX redlines**: [references/anti-ai-redlines.md](./references/anti-ai-redlines.md)
- **Physics springs, ambient micro-gestures & IME-safe shortcuts**: [references/motion-and-interaction.md](./references/motion-and-interaction.md)
- **Cold-start kickoff, Codex prompt template, 4-viewport QA & safe rollout**: [references/cold-start-and-qa.md](./references/cold-start-and-qa.md)
- **Optional visual asset pack (Folio v4 12-mood moons + gesture frames)**: [resources/moons-v4.json](./resources/moons-v4.json)

---

## The 6-Phase Cold-Start-to-Ship Workflow

### Phase 0: Cold-Start Scoping & Real-Data Audit (Never Design Blind)

1. **Determine Data Reality Before Drawing a Single Pixel**:
   - **Existing app refactor**: Inspect real database row counts, text lengths (e.g., 3,000-character technical notes vs one-line memos), item cardinality (e.g., 153 lessons vs 5 items), and temporal sparsity (e.g., current month empty while previous month holds records).
   - **Cold start (greenfield)**: Write down the realistic content shape of every core screen (title length, body length, typical item count, empty state, peak density state) using the checklist in [cold-start-and-qa.md](./references/cold-start-and-qa.md).
2. **Lock Aesthetic Anchors**:
   - Default signature baseline: **Moon Diary Dark (`#121212`) + Notion Paper Light (`#F9F8F6`)**, **Things 3 / Bear** calm single-column paper rhythm, **Linear / Raycast** crisp navigation & keyboard speed.
   - If the user provides visual reference screenshots, match exact luminance, surface contrast, and proportions — never imitate halfway.
3. **Strip Low-Value Noise Early**: Remove redundant subtitles, decorative banners, fake KPI boxes, breadcrumb bars, and instructional prose before writing layout code.

### Phase 1: Borderless Canvas & 95% Monochrome Discipline

Read [references/tokens-and-themes.md](./references/tokens-and-themes.md) before writing CSS/theme tokens.

- **Borderless Canvas First**: Place content directly on the primary canvas (`#121212` dark / `#F9F8F6` light). Establish hierarchy through typographic scale, generous negative space, and whisper `rgba` hairline dividers (`0.06–0.10` opacity) — never concentric card-in-tray boxes.
- **95% Restrained Monochrome**: Primary actions, checkboxes, active navigation highlights, and progress bars stay monochrome (`#F0F0F0/#121212` dark; `#2C2C2A/#FFFFFF` light). Reserve signature accent color strictly for ≤5% meaningful focal elements (hero illustration/mood icons, today ring, heatmap/sparkline data intensity).
- **Independent Dual-Theme Calibration**: Never copy dark accent hues onto light surfaces unchanged. Light mode requires its own warm paper ramp (`#F9F8F6` / `#F3F2EF` / `#FFFFFF`), adjusted hairline contrast, and dedicated illustration palette (deeper warm ink, muted honey highlights, subtle rim stroke).
- **Pure-Icon Controls**: Theme toggle is a pure-icon rotating Sun ↔ Crescent button with zero text labels. Visual pickers display zero text clutter underneath icons (surface hovered item labels quietly in the modal header).

### Phase 2: Viewport-Calibrated Scale & Layout Archetypes

Read [references/proportions-and-layouts.md](./references/proportions-and-layouts.md) and [references/anti-ai-redlines.md](./references/anti-ai-redlines.md).

- **Never Port Small-Window Proportions onto Desktop Browsers**: A `720px` column with `12–13px` type looks balanced inside a `1080×720` desktop window, but looks miniature and lost in void on `1440×900`–`1920×1080` displays.
- **Assign Context-Aware Measures**:
  - Auth / Focused modal: `380px`
  - Settings / Preferences: `720px`
  - Single-column action sheet: `800px`
  - Reading, Notes & Search studios: `860px`
  - Time-Horizon Review Studio (`月历 | 全年`): `1000px`
  - Multi-stage 2-column Docs / Curriculum studios: `1040px`
- **Desktop Scale Baseline**: `14.5px` body, `28px` H1 (`-0.03em`), `14px` sidebar items (`236px ↔ 60px` GPU-fixed floating morphing island or flush rail), `36–38px` desktop controls (`44px` auth/touch targets), `16px` default long-form Markdown reading/writing font size, `clamp(32px, 5vh, 56px)` top breathing room.
- **Select Clean Archetypes Over Clutter**:
  - Split expressive large-icon calendars and annual 52-week heatmaps by **time horizon** (`月历` left full month + right sticky day detail; `全年` 5 KPIs + 52-week heatmap + 2-col trends) so both fit 100% above the fold — never stack both into a truncated column or rotate a 52-week heatmap vertically.
  - Replace 10+ wrapping filter pills (3-row walls) with a sticky `288px` collapsible left tree rail on desktop and an auto-centering horizontal pill strip on mobile.
  - Replace generic 2px sidebar progress bars with a zero-unmount domain-native micro-instrument (see [references/floating-morph-sidebar.md](./references/floating-morph-sidebar.md)).
  - Anchor primary page capsules in normal flow beneath their stage instead of `position: fixed` overlays that collide with scrolled content below.
  - Lock CSS grids containing tables/code blocks with `grid-template-columns: minmax(0, 1fr); min-width: 0;`.

### Phase 3: Physics Motion, Micro-Interactions & IME-Safe Ergonomics

Read [references/motion-and-interaction.md](./references/motion-and-interaction.md) and [references/floating-morph-sidebar.md](./references/floating-morph-sidebar.md).

- **Zero-Lag Physics**: Stationary UI stays 100% calm; craft reveals itself in motion. Use responsive springs ($\zeta \approx 0.81\text{–}0.85$: `shell 380/30/0.9`, `tap/pill 520/34–36/0.85`), **zero-wait Frame-0 route mount (`140–160ms`)** and **simultaneous `mode="popLayout"` icon cross-rotation** (never `mode="wait"` artificial stalls), GPU `scaleX`/`pathLength` progress, and full `prefers-reduced-motion` compliance.
- **Zero-Reflow Morphing**: Isolate floating morphing sidebars in `position: fixed` (`contain: layout style`), `memo()` heavy SVG grids with guarded `ResizeObserver`, and never unmount/remount headers or footers mid-morph (use single-DOM brand + FLIP `layout="position"` utility glide).
- **Ambient Life Without Noise**: If using expressive icons/mascots, stagger micro-gestures via golden ratio (`((seq++) * 0.618033989) % 1`), scale amplitude proportionally to icon size, keep empty/placeholder states strictly motionless, and pause cleanly on `document.hidden`.
- **Keyboard & Chinese IME Craft**:
  - Always guard shortcuts with `!event.isComposing && event.keyCode !== 229` and skip editable controls (`input, textarea, select, [contenteditable]`).
  - Defer `/` search focus via `requestAnimationFrame` after `preventDefault()` to avoid stray `/` insertion, and handle `<input type="search">` `Escape` with `preventDefault()` → clear-then-blur-to-`#main-content`.
  - Clear `role="dialog"` on frame 0 when closing modals (`useIsPresent()`) so global shortcuts resume instantly.
  - Provide long-document ergonomics: `Ctrl/Cmd + S` quick save, sticky translucent bottom save footer, and smart empty-state shortcuts (e.g., jump to latest recorded month / current active item).

### Phase 4: Isolated Real-Data Preview & 4-Viewport Visual QA

Read [references/cold-start-and-qa.md](./references/cold-start-and-qa.md).

1. Seed an **isolated preview database/state** containing realistic production-shaped data (long 2,000+ char Markdown with tables & code blocks, multi-month sparse records, dense lists). Never write test data to production storage.
2. Run a zero-warning production build (`npm run build` / `mvn clean test` / equivalent).
3. Launch the local preview and verify interactively across **4 viewports × 2 themes**:
   - `1440×900` (Dark & Light — primary desktop proportion & contrast check)
   - `1280×800` (Dark — laptop viewport balance & sidebar collapse check)
   - `980×800` (Narrow desktop — wide table/code-block containment & top-right action visibility)
   - `390×844` (Mobile — `scrollWidth <= innerWidth`, bottom dock alignment, bottom-sheet modal, auto-scrolled horizontal pills)
4. Require **0 console errors** and **0 failed network requests**.

### Phase 5: Screenshot-Driven Second-Pass Polish & Safe Rollout

1. **Visually Inspect Every Captured Screenshot Directly**: Never trust DOM bounding boxes alone. Look specifically for:
   - CJK + monospace kerning glitches (never apply `.mono` to mixed Chinese labels; wrap numerals only or use `font-variant-numeric: tabular-nums`).
   - Clipped buttons, off-center active pills, floating collisions, raw browser date/select icons, and underdamped indicator drift on resize.
2. **Always Execute a Second Polish Pass**: Fix every visual or behavioral defect discovered in Phase 4, rebuild, and re-verify the fixed states via fresh screenshots.
3. **Production Deployment Safety (When Deploying to a Live Server)**:
   - Trigger official DB backup first; snapshot pre-deploy `PRAGMA quick_check` and exact table row counts.
   - Deploy cleanly via versioned release directory (`/opt/<app>/releases/<timestamp>-<slug>`) with `755` directory permissions, atomic `current` symlink switch, and preserved rollback release.
   - Verify `systemctl is-active`, post-deploy `PRAGMA quick_check` + 100% identical row counts across all tables, and live HTTPS check across Dark, Light, and Mobile without exposing private data.
