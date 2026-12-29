# Floating Morphing Sidebar & Brand-Native Micro-Instruments

Blueprint for building a **120fps-grade floating rounded sidebar (`236px ↔ 60px`)** inspired by Linear, Apple native rails, and Quay — adapted cleanly for calm monochrome studios without gimmicky frosted-glass clutter.

---

## 1. GPU-Decoupled Geometry & Zero-Reflow Isolation

Never animate `width` on a `position: sticky` / normal-flow flex sibling when the adjacent workspace contains heavy SVG heatmaps, charts, or long Markdown documents — doing so forces full-document layout and React `ResizeObserver` churn on every animation frame.

Instead, **decouple the morphing shell from document flow**:

```css
/* Desktop (> 820px): Independent Fixed Floating Island */
.ms-wrap {
  position: fixed;
  top: 14px;
  bottom: 14px;
  left: 14px;
  z-index: 30;
  display: flex;
  pointer-events: none;
  user-select: none;
}

.ms-shell {
  position: relative;
  height: 100%;
  flex: none;
  isolation: isolate;
  pointer-events: auto;
  contain: layout style;
  will-change: width, border-radius;
}

/* Main Stage shifts smoothly via CSS while sidebar runs its own independent spring */
.app-frame.app-authenticated .app-stage {
  padding-left: var(--ms-stage-offset, 250px); /* 14px margin + 236px shell */
  transition: padding-left 0.3s cubic-bezier(0.22, 1, 0.36, 1);
}

.app-frame.app-authenticated[data-sidebar="collapsed"] .app-stage {
  --ms-stage-offset: 74px; /* 14px margin + 60px pill rail */
}

/* Mobile (<= 820px): Hide floating sidebar and preserve native 5-tab bottom dock */
@media (max-width: 820px) {
  .ms-wrap { display: none; }
  .app-frame.app-authenticated .app-stage { padding-left: 0; transition: none; }
}
```

### Calibrated Dimensions & Spring Parameters
- **Expanded**: `width: 236px`, `borderRadius: 20px`
- **Collapsed**: `width: 60px`, `borderRadius: 30px` (full vertical pill)
- **Shell Spring**: `{ type: 'spring', stiffness: 380, damping: 30, mass: 0.9 }` ($\zeta \approx 0.81$ — instant frame-0 takeoff, silky deceleration, zero jelly wobble)
- **Active Pill (`layoutId`) Spring**: `{ type: 'spring', stiffness: 520, damping: 36, mass: 0.85 }`
- **Shared Tooltip Track Spring**: `{ type: 'spring', stiffness: 680, damping: 42, mass: 0.85 }`
- **Footer Utility FLIP Spring**: `{ type: 'spring', stiffness: 440, damping: 34, mass: 0.88 }`
- **Row Press Tap Spring**: `whileTap={{ scale: 0.972 }}` (`stiffness: 560, damping: 34, mass: 0.8`)

---

## 2. The Locked Icon Axis (`0.0px` Horizontal Drift)

Every icon in the rail — brand mark, primary navigation items, progress instrument, and collapsed utility icons — MUST stay pinned to the exact same vertical centerline (`14px wrap + 10px row margin + 20px half icon slot = 44.0px`):

1. **Zero UA Button Padding**: Mixing `<a>` and `<button>` inside `.ms-row` causes `<button>` icons to shift `+6px` right due to browser default `padding: 1px 6px`. Always explicitly set `padding: 0;` on `.ms-row`.
2. **Constant Row Height**: Keep `.ms-row` at a uniform `40px` in both expanded and collapsed states (`border-radius: 12px`) so CSS height/radius transitions never fight Motion's `layoutId` active pill.
3. **Fixed-Width Curtain-Glide Copy**: Lock `.ms-nav-copy` and `.ms-orbit-copy` to their exact expanded measure (`width: 166px; flex: none;`). When the capsule sweeps closed, text and right-aligned counts stay rock-solid in world space and dissolve smoothly behind the sweeping edge (`opacity 0.075s, filter 0.085s blur(4px)` on collapse; `opacity 0.13s 0.03s, filter 0.14s 0.03s` on expand — never add an 80ms sluggish delay).
4. **No Header/Footer DOM Teleporting**:
   - **Header**: Keep `<BrandMark />` mounted in ONE persistent `.ms-row.ms-brand-row` (`aria-expanded={collapsed ? false : undefined}`). Position the right-side collapse button absolutely (`right: 12px`) and fade/scale it cleanly (`tabIndex={collapsed ? -1 : 0}`) when collapsed.
   - **Footer**: Keep pure-icon utility controls (`ThemeToggle`, `Settings`, `LogOut`) continuously mounted with `layout="position"` inside `<LayoutGroup>`. On collapse, hide the profile avatar+name (`position: absolute; opacity: 0; filter: blur(4px); pointer-events: none;`) and switch the utility group to `flex-direction: column` — Motion FLIP glides each icon cleanly onto the `x = 44px` vertical rail.
5. **Inset Capsule Focus Ring**: Override global `:focus-visible` inside `.ms-shell` so keyboard focus stays crisp inside the rounded edge:
   ```css
   .ms-shell :is(button, a):focus-visible {
     outline: 1.5px solid var(--focus-ring);
     outline-offset: -2px;
   }
   ```

---

## 3. Zero-Lag Shared Spring Tooltip (Collapsed Rail Only)

Render ONE shared tooltip node per sidebar (`AnimatePresence`), never per-row static tooltips:
- Measure label + hint + optional `<kbd>` shortcut chip synchronously via an invisible `.ms-tip-ruler` inside `useLayoutEffect([item.id, item.label, item.hint, item.kbd])` paired with `ResizeObserver`.
- Track the hovered/focused row's vertical midpoint (`rect.top + rect.height / 2 - rootRect.top`) and sync via `ResizeObserver` on `.ms-shell` if layout changes.
- Crossfade text cleanly with a max-2-layer `BlurSwap` component so rapid pointer sweeps never pile up DOM nodes.
- Surface quiet live context plus discoverable shortcut keycaps (e.g., `回顾 · 13 天打卡 [2]`, `Sylvaren · 展开侧栏 [[]`).
- Support keyboard roving focus (`ArrowUp`, `ArrowDown`, `Home`, `End`, `Escape` clears tooltip) inside `.ms-shell`.

---

## 4. Brand-Cohesive Micro-Instrument Pattern (Replacing Generic 2px Bars)

Never drop a perfunctory `2.5px` gray horizontal bar at the bottom of a crafted sidebar. Instead, design a **single persistent micro-instrument** that expresses real live progress using the app's visual language and survives `236px ↔ 60px` morphing with zero unmount:

### Reference Pattern: `LunarOrbitDial` (Celestial Horology Instrument)
- **Locked `40px` Left Slot (`32×32` SVG, always visible in both modes)**:
  - Whisper 12-tick astrolabe ring (`stroke-dasharray`) + subtle hairline orbital track.
  - Spring-animated accent gradient arc (`<motion.circle pathLength={visualRatio} />` rotated `-90°` to start at 12 o'clock).
  - Live trigonometrically placed luminous orbiting star-node at `(cx + r·cos θ, cy + r·sin θ)`. **Tip**: translate `<motion.g animate={{ x, y }}>` and animate inner circle `r` on hover rather than `<g>` `scale` so SVG `transform-origin` never drifts!
  - Inner miniature core emblem (e.g., crescent moon) encoding a second real-time signal (lit accent when today's check-in is complete; calm muted ink when pending).
- **Expanded Fixed-Width Copy Layer (`166px`, blur-dissolves cleanly on collapse)**:
  - **Top line**: Interactive `BlurSwap` label (at rest `学习星轨`, on hover `继续 Day N`) + masked monospace `RollingNumber` (`width: 1ch` per digit column) with `/Total`.
  - **Bottom line**: Real multi-stage constellation dot strip (1 node per actual stage — completed stages glow accent, active stage stretches into a `9px × 4.5px` haloed pill, upcoming stages remain whisper monochrome).
- **Collapsed Mode**: The exact `32px` dial remains centered on `x = 44px` like a watch complication; hovering glides the shared tooltip to show full telemetry (`学习星轨 · 15/153 (9.8%) · 今日已亮 [4]`).
- **Dual-Theme Calibration**: Pair glowing starlight gold on dark matte (`#FFECAF → #E6B958`) with burnished honey-brass on warm paper (`#DFB15B → #B17C24`) so contrast and jewelry-like refinement hold in both themes.
