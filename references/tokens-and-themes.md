# Color Tokens, Dual Themes & Typography Reference

Exact battle-tested design tokens distilled from **Folio** (JavaFX) and **Sylvaren v2** (Web). Adapt seamlessly to CSS custom properties, Tailwind v4 `@theme`, JavaFX CSS, SwiftUI, or Flutter `ThemeData`.

---

## 1. Moon Diary Dark (`:root` / Default)

Neutral pure-charcoal ramp with zero blue/purple cast. Warmth enters strictly through the ≤5% reserved accent slot.

| Token | Hex / Value | Role |
| :--- | :--- | :--- |
| `--bg-canvas` | `#121212` | Primary borderless page canvas |
| `--bg-sidebar` | `#171717` | Left navigation rail & mobile dock base |
| `--bg-input` | `#1A1A1A` | Text fields, search bars, code blocks |
| `--float-pill-bg` | `#1D1D1D` | Floating / flow-anchored action capsules |
| `--pill-bg` | `#1E1E1E` | Segmented control tracks & quiet filter pills |
| `--bg-card` | `#1F1F1F` | Modal dialogs, popovers, two-tone card body |
| `--bg-hover` | `#212121` | Subtle row / button hover fill |
| `--bg-active` / `--bg-card-top` | `#272727` | Active nav item, card cover strip |
| `--picker-hover` / `--pill-active` | `#2B2B2B` | Active filter pill, picker hover cell |
| `--picker-selected` | `#333333` | Selected picker tile |
| `--border-row` | `rgba(255, 255, 255, 0.06)` | Whisper row hairline divider |
| `--border` | `rgba(255, 255, 255, 0.08)` | Section & sidebar structural hairline |
| `--border-card` | `rgba(255, 255, 255, 0.10)` | Card, modal, input resting border |
| `--border-hover` | `rgba(255, 255, 255, 0.17)` | Interactive hover / focus border |
| `--scrim` | `rgba(0, 0, 0, 0.50)` | Modal backdrop (pair with `blur(5px)`) |
| `--ink-1` | `#F0F0F0` | Primary headings & body copy |
| `--ink-2` | `#B3B3B3` | Secondary text, inactive nav labels |
| `--ink-3` | `#8A8A8A` | Metadata, timestamps, subtle icons |
| `--ink-placeholder` | `#646464` | Input placeholder text |
| `--btn-primary-bg` / `-fg` | `#F0F0F0` / `#121212` | Crisp monochrome primary button (hover `#FFFFFF`) |
| `--danger` | `#E06C65` | Destructive action / error ink only |
| `--shadow-subtle` | `0 1px 2px rgba(0,0,0,0.24), inset 0 1px 0 rgba(255,255,255,0.04)` | Recessed pill / card lift |
| `--shadow-float` | `0 16px 44px rgba(0, 0, 0, 0.54)` | Popovers, dialogs, floating sheets |

---

## 2. Notion Paper Light (`:root[data-theme="light"]`)

Warm gallery paper ramp — never harsh sterile `#FFFFFF` canvas with cold `#E5E7EB` gray borders.

| Token | Hex / Value | Role |
| :--- | :--- | :--- |
| `--bg-canvas` | `#F9F8F6` | Warm Notion paper page canvas |
| `--bg-sidebar` | `#F3F2EF` | Warm recessed sidebar & code block surface |
| `--bg-card` / `--bg-input` | `#FFFFFF` | Crisp elevated card, dialog, input surface |
| `--bg-card-top` | `#F0EFED` | Two-tone card top cover band |
| `--pill-bg` | `#F0EFEC` | Segmented control track & filter pills |
| `--bg-hover` | `#EFECE8` | Warm stone hover wash |
| `--bg-active` | `#E8E6E1` | Active sidebar row & pressed surfaces |
| `--pill-active` | `#E5E3DE` | Active filter pill |
| `--border-row` | `rgba(44, 44, 42, 0.065)` | Whisper row divider |
| `--border` | `rgba(44, 44, 42, 0.085)` | Section & sidebar hairline |
| `--border-card` | `rgba(44, 44, 42, 0.105)` | Card, modal, input border |
| `--border-hover` | `rgba(44, 44, 42, 0.20)` | Interactive hover border |
| `--scrim` | `rgba(44, 44, 42, 0.18)` | Soft light modal backdrop |
| `--ink-1` | `#2C2C2A` | Primary charcoal ink (never harsh `#000000`) |
| `--ink-icon` | `#383836` | High-contrast active icon & today pill ink |
| `--ink-2` | `#76736E` | Secondary warm gray copy |
| `--ink-3` | `#8D8B86` | Metadata, dates, quiet hints |
| `--ink-placeholder` | `#A4A19B` | Input placeholder |
| `--btn-primary-bg` / `-fg` | `#2C2C2A` / `#FFFFFF` | Crisp monochrome primary button (hover `#1D1D1B`) |
| `--danger` | `#C24942` | Destructive action / error ink |
| `--shadow-subtle` | `0 1px 2px rgba(44, 44, 42, 0.05)` | Subtle elevation |
| `--shadow-float` | `0 12px 36px rgba(44, 44, 42, 0.11)` | Elevated popovers & pickers |

---

## 2.5 Floating Island Surface & Bespoke Instrument Tokens

When pairing a floating rounded sidebar (`236px ↔ 60px`) with a bespoke brand emblem or celestial progress dial (e.g., `BrandMark` obsidian squircle & `LunarOrbitDial`), keep both themes independently calibrated:

| Semantic Slot | Dark (`#121212`) | Light (`#F9F8F6`) | Role |
| :--- | :--- | :--- | :--- |
| `--ms-face` | `#181817` | `#FDFCFA` | Floating sidebar island surface (whisper elevation above canvas) |
| `--ms-edge` | `rgba(255, 255, 255, 0.085)` | `rgba(44, 44, 42, 0.09)` | Inset hairline border around floating shell |
| `--ms-specular` | `rgba(255, 255, 255, 0.06)` | `rgba(255, 255, 255, 0.92)` | Top-edge `1px` inset light catch |
| `--ms-active` | `#272726` | `#EFECE7` | Active morphing navigation pill |
| `--ms-tip-bg` / `-fg` | `#2B2B2A` / `#F4F3F0` | `#2C2C2A` / `#F9F8F6` | High-contrast dark floating rail tooltip in both themes |
| `--ms-orbit-start` → `-end` | `#FFECAF` → `#E6B958` | `#DFB15B` → `#B17C24` | Progress dial gradient (starlight gold dark; burnished brass light) |
| `--ms-orbit-star` / `--ms-node-done` | `#FFF7DE` / `#FEDA7C` | `#986514` / `#C68E2D` | Orbiting tip node & completed stage constellation dots |
| `--brand-tile-top` → `-bottom` | `#2B2A27` → `#181817` | `#32312E` → `#1D1C1A` | Obsidian Apple-squircle brand jewel tile |

---

## 3. The 95% Monochrome Accent Law & Dual-Theme Illustration Formula

**Rule**: Keep 95%+ of the UI strictly neutral monochrome. Use your signature warm accent ONLY on:
1. Expressive signature illustrations/icons (e.g., 12-mood moons)
2. Today's active date marker (`--today-pill-border`)
3. Continuous data intensity (heatmaps & dot-matrix sparklines)

**NEVER** paint primary CTA buttons, nav active pills, category tags, badges, or generic borders with bright yellow/purple/neon accents.

### Dual-Theme Illustration Palette Adaptation (Folio v4 Formula)
Never reuse raw dark-mode bright yellow (`#FEDA7C`) and `#121212` ink directly on `#F9F8F6` paper — it looks glaring and detached. Always build a dedicated light-mode illustration ramp:

| Semantic Slot | Dark Theme (`#121212`) | Light Theme (`#F9F8F6`) | Why |
| :--- | :--- | :--- | :--- |
| Lit highlight (`--moon-light`) | `#FEDA7C` | `#F1CC82` | Lower glare, honey warmth against warm white |
| Shadow side (`--moon-shadow`) | `#A19680` | `#C5B8A4` | Lighter warm stone so shadowed icons stay gentle |
| Facial / line ink (`--moon-ink`) | `#121212` | `#433A30` | Deep espresso ink feels printed on paper |
| Translucent gesture (`--moon-hand`) | `rgba(0, 0, 0, 0.31)` | `rgba(88, 63, 39, 0.47)` | Warm sepia translucency instead of muddy gray |
| Rim outline (`--moon-rim`) | `transparent` | `rgba(118, 84, 46, 0.20)` | Subtle hairline separates honey tone from light paper |
| Unlit / empty circle (`--moon-unlit`) | `#303030` | `#E8E6E2` | Quiet placeholder disc |
| Dot-matrix idle / lit / peak | `#292929` / `#B59D63` / `#FEDA7C` | `#E5E3DF` / `#DFB763` / `#BA8426` | Invert luminance progression in light mode |

### Heatmap Intensity Scale & Calmer Empty Cells
- **Dark** (keep level-0 quiet against `#121212` so sparse real-world calendars look like woven dark texture rather than bright gray pegboards):
  `#1B1B1B` (0) → `#302B22` → `#41392B` → `#554A34` → `#6A5C3D` → `#806F47` → `#968251` → `#AD955B` → `#C4A964` → `#D8BB6C` → `#E9CA73` → `#F4D378` → `#FEDA7C` (12). Cell stroke: `rgba(255, 255, 255, 0.025)`.
- **Light**:
  `#EEECE7` (0) → `#F5EEDB` → `#F3E5C2` → `#F0DBA8` → `#EDCF8D` → `#E9C373` → `#E3B45A` → `#DAA342` → `#CC9230` → `#BA7F23` → `#A36C1A` → `#8B5A13` → `#70460D` (12). Cell stroke: `rgba(44, 44, 42, 0.035)`.
- **Rules**:
  1. In light mode, high-intensity heatmap cells get darker/richer (`#70460D` with white overlay text), NOT brighter.
  2. Even when underlying scoring uses finer levels (e.g. 12 bands), display a clean **5-stop visual legend** (`少 □ ■ ■ ■ ■ 多` sampling levels `0, 3, 6, 9, 12`) — 13-square legends look cluttered and reduce contrast clarity.

---

## 4. Typography & CJK-Latin Kerning Rules

```css
:root {
  font-family: Manrope, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei UI", "Segoe UI", -apple-system, sans-serif;
  --mono: "Cascadia Mono", ui-monospace, "SFMono-Regular", Consolas, monospace;
  font-feature-settings: "cv02", "cv03", "cv04", "cv11";
  font-synthesis: none;
  line-height: 1.62;
}
```

### Critical CJK + Numeric Kerning Rules
1. **NEVER put `.mono` on a container holding Chinese words** (e.g., `<span class="mono">近 28 天趋势</span>` or `<span class="mono">41,434 词条</span>`). Monospace fonts force awkward wide gaps around CJK glyphs.
2. **Instead**:
   - Either wrap **only the digits/dates** in `<span class="mono">41,434</span> 词条`, OR
   - Keep the UI font and apply `font-variant-numeric: tabular-nums;` for smooth aligned numerals inside mixed CJK labels.
3. **Code Block Syntax Harmony**: Match syntax highlight tokens to the paper temperature (desaturated rose keywords `#E09199`/`#A4374C`, warm amber functions `#DFC07D`/`#8F6116`, sage strings `#9EC496`/`#2F6B38`, muted stone comments `#7D7B75`/`#8C8982`). Avoid neon VS Code Rainbow themes on calm workspaces.
