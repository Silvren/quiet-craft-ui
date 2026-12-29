# Viewport Proportion Matrix & Layout Archetypes

The #1 cause of "something feels off" in desktop web apps is **misaligned spatial scale**: either bloated dashboard boxes or miniature `12px`/`720px` components floating in a `1440px–1920px` void. Use these calibrated dimensions as your default blueprint.

---

## 1. Context-Aware Desktop Column Measures

Never force every page into one identical `max-width`. Choose measure by task density:

| Page Archetype | Desktop Width | Side Gutter | Top Breathing Room | Why |
| :--- | :--- | :--- | :--- | :--- |
| **Auth / Login / Focused Modal** | `380px` | `32px` | Vertically centered | Confident focal form; `320px` feels cramped on 1440px+ |
| **Settings / Preferences** | `720px` | `36px` | `clamp(32px, 5vh, 56px)` | Scannable label-left / control-right rows |
| **Check-in Sheet** | `800px` | `36px` | `clamp(32px, 5vh, 56px)` | Clean single-column task rows & focused action rhythm |
| **Notes / Search / Dictionary** | `860px` | `36px` | `clamp(32px, 5vh, 56px)` | Fits 3-col cards, 2-col lookup grids, & `16px` long-form Markdown |
| **Time-Horizon Review Studio** | `1000px` | `36px` | `clamp(32px, 5vh, 56px)` | Fits `月历` (full month + right live detail) & `全年` (`15px` heatmap + 2-col trends) above the fold |
| **2-Col Docs / Curriculum Studio** | `1040px` | `36px` | `clamp(32px, 5vh, 56px)` | Fits `288px` sticky tree rail + `40px` gap + spacious reading sheet |
| **Mobile (`<= 820px`)** | `calc(100% - 32px)` | `16px` | `20px` | Full width with crisp 16px edge margins |

---

## 2. Calibrated Type & Control Scale (Desktop vs. Mobile)

| Element | Desktop (`> 820px`) | Mobile (`<= 820px`) | Notes |
| :--- | :--- | :--- | :--- |
| **Page H1** | `28px`, weight `700`, `-0.03em` | `24px`, weight `700` | Tight display tracking feels native |
| **Document Title H1** | `30px`, weight `700`, `-0.025em` | `24px` | Bear / Notion reading comfort |
| **Section / Course H2** | `18–24px`, weight `650–700` | `18–20px` | Clear step down from H1 |
| **Base Body** | `14.5px`, line-height `1.62` | `14.5px` | `12–13px` body looks miniature on desktop |
| **Long-Form Markdown** | `16px` default (`14–22px` user stepper), `lh 1.9` | `15–16px` | Essential for 2,000–5,000 char notes |
| **Secondary / Helper** | `13px` (`--ink-2` / `--ink-3`) | `12.5–13px` | Never drop important text below `12px` |
| **Sidebar Width & Row** | `236px ↔ 60px` floating morphing island (`40px` row, `14px` text) or flush rail | Hidden (top bar `54px` + bottom dock `48px` items) | GPU-fixed island + shared spring tooltip in rail mode (see `floating-morph-sidebar.md`) |
| **Primary / Outline Button** | `36–38px` height, `13.5px` font, `8px` radius | `38–42px` height | Auth CTA: `44px` height |
| **Input / Stepper** | `38–40px` height (`48px` hero search, `44px` auth) | `42–44px` height | Stepper width `136px` desktop (`124px` mobile) |
| **Hero / Calendar / Picker Icons** | Hero `56–64px`, Picker `54px`, Calendar `50px`, Detail `44px` | Calendar `36px`, Hero `52–56px` | Scale visual landmarks proportionally with canvas |
| **Stat Numerals (2-Line Pairs)** | Label `12px` over Value `20–22px` (`650`, tabular) | Label `12px` over `18px` | Replaces noisy KPI boxes completely |

---

## 3. Six Ready-to-Use Borderless Layout Archetypes

### Archetype 1: Collapsible Sidebar + Single-Column Action Sheet (Things 3 × Moon Diary)
- **Header**: Left `56px` interactive status/mood icon + H1 + inline subtitle/mood caption; Right custom sleek date pill (`< 2026.12.28 >`, raw `<input type="date">` overlaid at `opacity: 0` to hide ugly native calendar icons).
- **Progress Hairline**: `2px` animated monochrome completion bar spanning full column width directly under header.
- **Task Rows**: `68px` generous vertical rows separated solely by `1px solid var(--border-row)`. Include `18px` circular completion rings that spring-fill monochrome when target met, `136px` steppers, and quiet quick-increment chips (`+10`) that disappear once target is reached.
- **Settlement Footer**: Grounded bottom bar (`28px` bold total score with expandable detail drawer on left; Save/Draft buttons on right). On mobile (`<= 820px`), lifts into a translucent floating bar cleanly above the bottom dock (guarded by `useIsPresent()` so it vanishes immediately on route change).

### Archetype 2: Time-Horizon Split Review Studio (`月历` | `全年` — `1000px`)
When an app pairs **large expressive monthly cells** (e.g., `46px` animated mood moons) with an **annual 52-week heatmap**, **NEVER stack both vertically in one scroll column** (doing so chops the 5-row calendar in half at day ~19 and hides clicked day details below the fold), and **NEVER rotate a 52-week heatmap vertically** (`7.4:1` skinny strip breaks left-to-right time reading and laptop/mobile proportions).

Instead, split cleanly by **time horizon** on a single consistent `1000px` outer measure (so the top header and `月历 | 全年` segmented switcher stay pixel-locked with zero horizontal jump):
- **Tab 1 — `月历` (Default, 100% Above the Fold)**:
  - Desktop (`> 980px`): `grid-template-columns: minmax(0, 1.32fr) minmax(300px, 0.88fr); gap: 40px;` separated by a `1px` vertical hairline.
  - **Left column**: `YYYY.MM < >` + contextual `"回到本月"` + whisper 1-line monthly summary (`本月 10 天 · 均分 68.1`), followed by the complete 5–6 row `46px` expressive calendar grid (`y <= ~690px` — zero cut-off on `900p` & `1080p`!) and a flow-anchored `+ Today` (or empty-month `"查看最近记录（X月）→"`) capsule beneath.
  - **Right column (`position: sticky; top: 28px;`)**: Live Selected Day Detail (`46px` interactive mood icon, date title, `< >` day steppers, 3-column tabular metrics with explicit `.denom` class, collapsible notes, and AI review) — clicking any calendar cell updates beside your eyes with **zero scrolling**.
  - Narrow desktop (`<= 980px`) & Mobile: Gracefully stacks into a clean single column with a top hairline divider.
- **Tab 2 — `全年` (Macro Annual View, 100% Above the Fold)**:
  - **Top**: Equal-width 5-column annual macro stat strip (`border-block: 1px solid var(--border)`, `24px` bold tabular values).
  - **Middle (Hero)**: Flush-left 52-week heatmap (`15px` crisp squares across `1000px`, no redundant left weekday gutter, clickable month labels `[12月]` above, left quiet hint + right 5-stop legend `少 □ ■ ■ ■ ■ 多`). Clicking ANY day cell or month label jumps smoothly into `月历` with that exact month & day selected.
  - **Bottom**: Side-by-side 2-column trend charts (`每周日均分` + `近一年累计积分`, stacking at `<= 980px`). Total height fits cleanly inside `~760px` (100% above the fold on `900p` & `1080p`!).
  - **No Double-Heatmap Noise**: Never render a 28-day dot sparkline beneath a full-year heatmap.

### Archetype 3: Two-Tone Card + Guide-Line Tree Home (Notion × Bear)
- **Single-Row Filter & Search Bar**: Topic filter pills on left; right side holds a compact search box (`204px`, smoothly expanding to `248px` on focus) + archive toggle + primary `+ 新建` button. Never stretch a giant empty search box across 860px.
- **Recent Highlights (3-Column Grid)**: Two-tone cards (`56px` tinted top cover `--bg-card-top`, `28px` floating icon badge overlapping the seam, crisp title, **1-line stripped-Markdown excerpt**, bottom `date` + muted `topic` row).
- **Collapsible Folder Tree**: `40px` folder rows with quiet item count and hover-only `+` button; child rows (`38px`) nested beside a `1px` vertical guide line (`border-left: 1px solid var(--border-row)`).
- **Long-Form Reader & Editor**: Clean borderless document (`30px` title, `16px` body with font-size stepper `14–22px`, `Ctrl/Cmd + S` save, and **sticky bottom translucent save footer** with character count so editing 3,000+ chars never requires scrolling to the bottom to save).

### Archetype 4: Sticky Collapsible Tree + Editorial Detail Studio (Linear / Notion Docs — 1040px)
- **When to use**: Whenever a module has >6–8 categories or >30 ordered items (courses, docs, wikis, multi-stage roadmaps).
- **Desktop (`> 820px`)**: `grid-template-columns: 288px minmax(0, 1fr); gap: 40px;`.
  - Left rail: `position: sticky; top: 28px; max-height: calc(100svh - 110px); overflow-y: auto; border-right: 1px solid var(--border);`. Collapsible stage groups with `done/total` ratios and `1px` branch lines; auto-expands active stage while letting users peek at any other stage.
  - Right pane: Spacious editorial sheet + quiet `"回到当前"` jump chip in page header when browsing elsewhere + **2-column Prev / Next pager cards** at bottom.
- **Mobile (`<= 820px`)**: Swap tree rail for a hidden-scrollbar horizontal pill strip (auto-scrolling active pill to center via `scrollIntoView({ behavior: 'smooth', inline: 'center', block: 'nearest' })`) + list ↔ detail drill-down with explicit back button.

### Archetype 5: Search-First 2-Column Studio + Keyboard Flashcards (Raycast × Anki — 860px)
- **Hero Search**: `48px` rounded input with subtle `/` keyboard shortcut hint inside (hides while typing) and instant suggestion popover.
- **Recent / Browse Grid**: Use a clean **2-column grid** (`grid-template-columns: repeat(2, minmax(0, 1fr))`) on desktop (`> 640px`) instead of a sparse single column leaving 60% horizontal void.
- **Flashcard / Practice Mode**: Large centered display word (`44px`), `Space/Enter` to reveal, `1–4` rating buttons with quiet muted keycaps (`<kbd>`).

### Archetype 6: Calm Centered Auth Screen (`380px`)
- Centered vertically with `64px` signature emblem, `28px` wordmark, 1-line quiet subtitle (`13.5px` `--ink-3`), `44px` inputs with inline password visibility toggle, full-width monochrome `44px` primary submit button, and top-right pure-icon theme toggle.

---

## 4. Non-Negotiable CSS Structural Defenses

1. **Grid Blowout Protection (Tables & Code Blocks)**: Every single-column or split grid containing Markdown, `<pre>`, or `<table>` MUST specify:
   ```css
   .doc-page { display: grid; grid-template-columns: minmax(0, 1fr); min-width: 0; }
   .doc-body { min-width: 0; max-width: 100%; }
   .doc-body table { display: block; width: max-content; max-width: 100%; overflow-x: auto; }
   ```
   Without `minmax(0, 1fr)`, a `780px` table at `980px` viewport silently widens the grid track and clips top-right toolbar buttons!
2. **Mobile Dock Stability**: Render mobile bottom navigation as a clean semantic 5-column CSS grid. If adding a spring-sliding active background, use Motion `<LayoutGroup>` + `layoutId="mobile-dock-pill"` inside the active link (`position: relative; isolation: isolate;`) — NEVER attach a `ResizeObserver` + `offsetLeft` sliding indicator to a container that toggles `display: none` ↔ `display: grid` across breakpoints.
3. **Specificity Protection for Responsive Hide/Show**: Never rely on an un-scoped utility class `.back-btn { display: none; }` when another utility class (`.text-button { display: inline-flex; }`) is declared later in the bundle. Scope responsive toggles specifically (e.g., `.detail-pane .back-btn { display: none; }`).
