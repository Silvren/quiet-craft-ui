# Anti-AI Visual Redlines & Regression Guardrails

Run every design and every screenshot review against these **28 veto-level redlines**. If any item triggers, fix it immediately before showing the user.

---

## Visual & Aesthetic Redlines (1–12)

1. **NO Concentric Card-in-Tray Boxes**: Never wrap content in a gray tray containing white cards containing gray sub-cards. Place content directly on `#121212` / `#F9F8F6` using `1px` whisper `rgba` hairlines and whitespace.
2. **NO Generic 4/5-Box KPI Walls**: Never create rows of identical bordered metric cards with icons, sparklines, and "+12% vs last week" deltas for personal tools. Use clean 2-line borderless typographic stat pairs.
3. **NO Accent Color Spam**: Never paint category badges, item counts, tabs, focus borders, and CTA buttons in bright yellow, violet, or electric blue. Enforce 95% monochrome; save accent strictly for ≤5% meaningful visual focal points.
4. **NO Half-Imitated Palettes**: Never mix cool Tailwind grays (`#1e293b`, `#64748b`, `#f8fafc`) onto warm paper (`#F9F8F6`) or pure dark (`#121212`). Warm paper requires warm neutral grays (`#2C2C2A`, `#76736E`, `#EFECE8`); dark canvas requires pure neutral charcoal (`#121212`, `#171717`, `#1F1F1F`).
5. **NO Copy-Pasted Dark Illustrations on Light Backgrounds**: Light mode illustrations/icons MUST have a dedicated warmer/deeper palette and subtle rim outline so they belong to the paper.
6. **NO Multi-Row Pill Walls**: When categories exceed ~6–7 items (e.g., 13 stages), NEVER wrap them into 3–4 noisy pill rows above the workspace. Collapse them into a sticky left tree rail on desktop and a hidden-scrollbar horizontal strip on mobile.
7. **NO Redundant Chrome**: Eliminate top SaaS breadcrumb bars, duplicate page titles inside sidebars, "Quick Actions" banners, or repeated "Recent / Active" sidebar trees when a clean 5-item primary nav already exists.
8. **NO Verbose AI Explanatory Copy**: Cut sentences like *"在这里您可以高效地管理您的每日学习打卡进度与心得体会"*. Keep UI text crisp, human, and scannable (1–4 words for labels, 0 filler descriptions).
9. **NO Text Labels on Pure-Icon Theme Toggles or Visual Pickers**: Theme switcher is pure rotating Sun ↔ Crescent icon (`aria-label`/`title` for accessibility only). Icon/emoji pickers have zero text labels under icons (show hovered item name cleanly in the dialog header).
10. **NO Miniature Floating Desktop Layouts**: Never drop a `720px` container with `12px` body text and `30px` buttons into a `1440px–1920px` browser window. Calibrate measure (`800 / 860 / 1040px`) and scale (`14.5px` body, `28px` H1, `36–38px` controls).
11. **NO Giant Empty Full-Width Search Bars**: In list/notes pages, keep search compact (`200–250px`) inline with filter controls rather than an awkward `860px`-wide empty strip.
12. **NO Raw Ugly Browser Form Chrome**: Hide harsh native `<input type="date">` icons inside custom sleek date pills (`opacity: 0` overlay) and style `<select>` consistently with hairline borders and custom padding.

---

## Layout, Motion & Interaction Redlines (13–20)

13. **NO Fixed Floating Pills Overlapping Content**: Never pin a `position: fixed; bottom: 24px` button over the center of a scrollable page where it collides with detail sections below. Anchor action capsules cleanly in document flow beneath their parent stage (or hide on mobile where the bottom dock owns primary navigation).
14. **NO Wide Table / Code-Block Grid Blowout**: Always set `grid-template-columns: minmax(0, 1fr); min-width: 0;` on document containers and `overflow-x: auto` on `<table>` and `<pre>` — verify at `980×800` narrow desktop!
15. **NO Mixed CJK Inside `.mono` Fonts**: Never apply monospace font families to mixed Chinese+number strings (`近 28 天趋势`, `41,434 词条`). Wrap only digits in `.mono` or use `font-variant-numeric: tabular-nums`.
16. **NO Sluggish Route Exit Blank Flashes**: Keep page/tab exit animations ≤80–100ms (`ease-out`, opacity only or tiny 4–6px shift). Never use slow springs on `AnimatePresence mode="wait"` exits or route switches feel broken/laggy.
17. **NO Stale Portal Bars After Route Change**: Guard fixed mobile floating bars with `useIsPresent()` so they unmount/hide immediately when navigating away.
18. **NO Modal Exit Blocking Shortcuts**: Remove `role="dialog"` on frame 0 when closing (`useIsPresent()`) so keyboard shortcuts (`1–5`, `[`, `Esc`) work instantaneously with zero dead window.
19. **NO Chinese IME Shortcut Collisions**: Every `keydown` handler (`1–5`, `/`, `[`, `Ctrl+S`, `Space`, `Enter`) MUST check `!event.isComposing && event.keyCode !== 229` and ignore active inputs/textareas so Pinyin candidate selection is never hijacked.
20. **NO Empty-State Dead Ends When Historical Data Exists**: If a calendar/feed opens on an empty current period while past records exist, provide a single quiet one-click jump (`查看最近记录（X月）→`) and a `"回到本月"` / `"回到当前"` anchor when browsing history.
21. **NO Redundant Double-Heatmaps or Left-Indented Pegboard Heatmaps**: Never render a 28-day dot sparkline beneath a 52-week heatmap; omit the `20px` left weekday gutter so the matrix aligns flush left; put clickable month labels above the grid; deepen empty cells (`#1B1B1B` dark) and cap visual legends at 5 clean stops.
22. **NO Broad Descendant Selectors Overriding Animated Numbers**: Never style denominators with generic `dd span` when primary values render via `<AnimatedNumber>` (`<span>`) — always target an explicit class like `.day-detail-denom` and verify a **populated** detail state (not only an empty state) in visual QA!
23. **NO Flex-Flow Width Reflow or Unmount Teleporting on Morphing Sidebars**: Never animate `width` on an in-flow flex sidebar next to heavy SVG heatmaps, and never conditionally unmount/remount header or footer DOM nodes on collapse/expand. Isolate the shell in `position: fixed` (`contain: layout style`), `memo()` heavy SVG grids with guarded `ResizeObserver`, fix expanded `.copy` width for curtain-glide blur dissolve, keep the brand mark mounted in one node, and FLIP-glide footer icons via `layout="position"`.
24. **NO Generic 2px Horizontal Bars for Hero Sidebar Progress**: Never drop a lazy `2.5px` line at the bottom of a crafted sidebar. Build a domain-native, zero-unmount micro-instrument (e.g., `32px` orbital dial + multi-stage constellation strip + `1ch` rolling digits) that collapses cleanly into a rail jewel with rich tooltip context.
25. **NO Single-Column Overstuffing of Annual Heatmap + Large-Icon Calendar (and NO Vertical 52-Week Heatmaps)**: Never stack a 52-week heatmap directly above a 5-row `46px` expressive calendar (chops the calendar in half and buries day detail below the fold), and never rotate a 52-week heatmap vertically (`7.4:1` noodle breaks left-to-right time reading). Split by time horizon into above-the-fold `月历` (left full month + right sticky live detail) and above-the-fold `全年` (5 KPIs + `15px` heatmap + 2-col trends).
26. **NO `<a>` vs `<button>` Padding Axis Drift or Clipped Focus Rings in Floating Rails**: Always explicitly set `padding: 0;` on `.ms-row` so `<button>` UA horizontal padding never shifts rail icons `+6px` right of `<a>` links, and use inset `:focus-visible { outline-offset: -2px; }` inside rounded floating capsules.
27. **NO Chromium `<select>` Double-Arrows**: Always style custom `<select>` controls with `-webkit-appearance: none; -moz-appearance: none; appearance: none;`, `select::-ms-expand { display: none; }`, and `select::picker-icon { display: none; }` — and never clobber custom chevron `background-image` with `background:` shorthand in feature CSS (use `background-color:`).
28. **NO `mode="wait"` Route/Theme Lag or Broad SVG Selectors Overriding Status Accents**: Never stall route switches or theme icon swaps behind `AnimatePresence mode="wait"` (use Frame-0 mount on `TransitionView` and `mode="popLayout"` on rotating icons). Never let broad `.btn svg { color }` rules swallow nested accent status checks, and animate SVG circle `r` rather than `<g>` `scale` on translated coordinates to avoid `transform-origin` drift.
