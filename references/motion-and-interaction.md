# Physics Motion, Micro-Interactions & IME-Safe Ergonomics

**Guiding Principle**: Stationary UI stays 100% calm and identical to a crisp editorial sheet; motion reveals craftsmanship only when you touch, hover, or navigate. Never add bouncy jelly overshoot, linear robotic transitions, or decorative loops.

---

## 1. Unified Timing & Spring Parameters

Works seamlessly across **Web (`motion/react`, CSS, WAAPI)** and **Desktop (JavaFX `AnimationTimer`, SwiftUI, Flutter)**:

| Category | Physics / Easing | Duration / Settling | Use Cases |
| :--- | :--- | :--- | :--- |
| **Standard CSS Transition** | `cubic-bezier(0.22, 1, 0.36, 1)` | `110–140ms` | Color, background, border, opacity ONLY (never fight Motion `transform` springs) |
| **Morphing Shell Spring** | `stiffness: 380, damping: 30, mass: 0.9` ($\zeta \approx 0.81$) | Instant takeoff, ~280ms settle | Floating sidebar `236px ↔ 60px`, panel morphs (avoid stiff $\zeta > 0.92$) |
| **Responsive Tap & Active Pill** | `stiffness: 520, damping: 34–36, mass: 0.85` | Crisp settle | Sidebar active pill (`layoutId`), `whileTap={{ scale: 0.968 }}`, check pop, accordion chevrons |
| **Shared Tooltip Track Spring** | `stiffness: 680, damping: 42, mass: 0.85` | Telepathic follow | Collapsed-rail single gliding tooltip & segmented control leading edge |
| **Tactile Modal / Dialog Spring** | `stiffness: 460, damping: 32, mass: 0.88` | Snappy settle | Centered picker card, bottom sheet entrance (`y: 12 -> 0, scale: 0.96 -> 1`) |
| **Desktop Physics Spring (JavaFX)** | `mass: 1, stiffness: 320, damping: 28` | Converge & stop | Sidebar collapse, interruptible layout transitions, magnetic return |
| **Page / Tab Transition** | `ease: [0.22, 1, 0.36, 1]` | **Zero-wait Frame-0 mount** (`140–160ms`, `y: 5 -> 0` or `x: ±7 -> 0`) | Primary routes & sub-tabs — NEVER stall behind `AnimatePresence mode="wait"` exit pauses |
| **Numeric & GPU Progress** | `stiffness: 360–420, damping: 30–34` | Natural settle | Odometer `RollingNumber`, GPU `scaleX` progress bars, SVG `pathLength` rings |

> **Subpixel Sharpness Tip (Windows 100% DPI)**: Avoid `whileHover={{ y: -1 }}` on crisp text buttons — fractional vertical transforms blur CJK/Latin text on 1× displays. Keep hover crisp via subtle background/border contrast and reserve `transform` for tactile `whileTap={{ scale: 0.968 }}`.

### Desktop Magnetic Interaction Bounds (Optional for Primary Desktop Actions)
- **Sense radius**: `60–100px`
- **Max displacement**: `4–8px` (reduce by ~70% on dense secondary buttons so clicking never feels slippery)
- **Hover scale**: `1.02–1.05` | **Press scale**: `0.95–0.98`
- **Critical rule**: Keep hit-testing bounds anchored on the un-translated parent container so rapid edge hover never causes jitter or residual offset after mouse-out.

---

## 2. Signature Micro-Interactions

### A. Pure-Icon Simultaneous Cross-Rotating Theme Toggle
- No text labels (`aria-label` + `title` only).
- Wrap `<Sun />` ↔ `<Moon />` in a fixed `18×18` CSS Grid cell (`grid-area: 1 / 1`) with **`AnimatePresence mode="popLayout"`** (NEVER `mode="wait"`, which stalls 220ms before the incoming icon appears!):
  - Enter: `{ opacity: 0, rotate: -72, scale: 0.55 }` → `{ opacity: 1, rotate: 0, scale: 1 }`
  - Exit: `{ opacity: 0, rotate: 72, scale: 0.55 }` with spring `{ stiffness: 460, damping: 28, mass: 0.85 }`.

### B. GPU Progress Bars, Spring Goal Rings & Odometer Counters
- **Horizontal Progress Bars**: Render `<div role="progressbar">` with an inner `<motion.span>` animated via **`scaleX` (`transform-origin: left`)** — zero layout reflow, and bloom smoothly to accent gold on 100% completion.
- **Things 3 Circular Goal Ring**: `18×18px` SVG ring animating `<motion.circle pathLength={clamped} />` (`stiffness: 420, damping: 32`). On `ratio >= 1`, swap to solid monochrome disc with spring-popping `<Check />` (`scale: 0.45 -> 1`).
- **Odometer `RollingNumber`**: Vertical masked digit columns (`0–9` strip driven by `useSpring`) with **`width: 1ch`** so animated digits align identically with adjacent monospace suffixes (`/153`).
- **Press-and-Hold `NumberStepper`**: Tight `±10px` vertical digit swap (`stiffness: 520, damping: 34`) plus pointer hold repeat (`340ms` initial delay → `65ms` repeat interval, cleared on `pointerup/leave/cancel/unmount`).
- **Spring Accordion Chevrons**: Rotate a single `<ChevronRight />` (`0° ↔ 90°`) with `springs.responsive` paired with `AnimatePresence` height disclosure instead of abruptly swapping `<ChevronRight>`/`<ChevronDown>` icons.

### C. Golden-Ratio Staggered Ambient Micro-Gestures (WAAPI)
When rendering a grid of expressive icons (e.g., 12–31 monthly mood faces):
1. **Stagger initial phase via golden ratio**: `const phase = ((sequence++) * 0.618033989) % 1; const delay = 450 + phase * 5200 + Math.random() * 160;` — guarantees adjacent grid cells never twitch in unison.
2. **Scale displacement to icon size**: `const ratio = size / 52;` so small `36px` mobile icons stay subtle and `64px` hero icons stay balanced.
3. **Emotion-appropriate cadence**: Energetic states rest `4–8s`; neutral/tired states rest `11–21s`; empty/unrecorded states are **always 100% motionless**.
4. **Lifecycle hygiene**: Cancel animations cleanly on unmount, pause on `document.hidden` (`visibilitychange`), and skip entirely under `prefers-reduced-motion: reduce`.

---

## 3. Keyboard Ergonomics & Chinese IME Safety

### Standard Keyboard Map (Linear / Raycast / Anki Grade)
| Context | Shortcut | Action |
| :--- | :--- | :--- |
| **Global (authenticated)** | `1`–`5` | Switch primary navigation views |
| **Global** | `,` | Open Settings |
| **Global** | `[` | Collapse / expand desktop sidebar |
| **Desktop Sidebar Rail** | `↑` / `↓` / `Home` / `End` | Rove focus across sidebar links & controls (`Escape` hides tooltip) |
| **Icon / Mood Grid Picker** | `←` / `→` / `↑` / `↓` | Navigate 4×3 picker cells by keyboard (`Escape` closes) |
| **Any Modal / Picker** | `Escape` | Close immediately (`stopPropagation()`) |
| **Document / Note Editor** | `Ctrl/Cmd + S` | Save immediately (prevent browser Save-Page dialog) |
| **Search / Notes / Dictionary** | `/` & `Escape` | `/` focuses search (`requestAnimationFrame` prevents stray `/`); 1st `Escape` clears query, 2nd `Escape` blurs to `#main-content` |
| **Flashcard / Quiz Review** | `Space` / `Enter` | Reveal answer (when not focused inside spelling input) |
| **Flashcard / Quiz Review** | `1` / `2` / `3` / `4` | Rate recall (`没记住` / `有点难` / `记得` / `熟练`) |

### Non-Negotiable Chinese IME & Modal Guards
Every keyboard shortcut listener MUST follow this exact guard sequence:

```js
function onKeyDown(event) {
  // 1. Chinese / Japanese / Korean IME composition guard (Pinyin candidates!)
  if (event.isComposing || event.nativeEvent?.isComposing || event.keyCode === 229) return

  // 2. Ignore modifier combos (unless explicitly handling Ctrl/Cmd+S)
  if (event.metaKey || event.ctrlKey || event.altKey) return

  // 3. Never hijack typing inside editable elements
  if (event.target?.matches?.('input, textarea, select, [contenteditable]')) return

  // 4. Pause global navigation while a modal dialog is genuinely open
  if (document.querySelector('[role="dialog"], dialog[open]')) return
}
```

### Search `/` & `<input type="search">` `Escape` Ergonomics
1. **Prevent Stray `/` Insertion**: When focusing a search field from a global `/` listener, call `event.preventDefault()` and defer focus by one frame (`requestAnimationFrame(() => inputRef.current?.focus())`) so Chromium never routes the `/` text event into the newly focused box.
2. **Two-Stage `Escape` Clear → Blur**: Native `<input type="search">` intercepts `Escape` to run its own clear action and keeps focus locked. Always call `event.preventDefault(); event.stopPropagation();` — if non-empty, clear query; if already empty, call `event.currentTarget.blur()` and return focus to `#main-content` (`{ preventScroll: true }`) so global shortcuts (`1–5`, `[`) resume immediately.

### Frame-0 Dialog Clearance Pattern
When animating a modal out with `AnimatePresence`, extract an inner dialog component and bind `role` to `useIsPresent()`:
```jsx
function ModalSurface({ ... }) {
  const isPresent = useIsPresent()
  return (
    <motion.div
      role={isPresent ? 'dialog' : undefined}
      aria-modal={isPresent ? 'true' : undefined}
      ...
    />
  )
}
```
Why: Without this, the exiting scrim keeps `role="dialog"` in the DOM for `160ms`, silently swallowing immediate post-close shortcuts like pressing `2` right after picking an item.

### Reduced Motion Baseline
Always wrap app roots in `<MotionConfig reducedMotion={reducedMotion ? 'always' : 'never'}>` and pair with:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
