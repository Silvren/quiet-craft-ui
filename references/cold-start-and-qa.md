# Cold-Start Kickoff, Agent Briefing, Multi-Viewport QA & Safe Rollout

Use this playbook to launch a brand-new UI from zero, direct a collaborator agent (like Codex), run visual QA, and ship cleanly to production without breaking live data.

---

## 1. Five-Minute Cold-Start Blueprint (Greenfield Projects)

Before creating components or CSS on a new project, lock these 6 decisions in writing:

1. **Primary Canvas & Theme Pair**: Default to **Moon Diary Dark (`#121212`) + Notion Paper Light (`#F9F8F6`)** with pure-icon rotating Sun ↔ Crescent toggle (respecting `prefers-color-scheme` on first load, persisting choice in `localStorage`).
2. **Single Reserved Accent Slot (≤5%)**: Name the exact 1–3 elements allowed to carry accent color (e.g., mood icons, today ring, heatmap/sparkline). Everything else — primary CTA, sidebar active pill, badges, focus states — stays monochrome.
3. **Navigation Spine**: ≤5 top-level views inside a `236px ↔ 60px` GPU-fixed floating morphing island (`1–5`, `,`, `[` shortcuts, shared rail tooltip with `<kbd>` chips, bespoke progress micro-instrument) + `54px` mobile topbar & 5-tab semantic mobile bottom dock. No redundant breadcrumb bar.
4. **Per-Page Measure Assignment**: Assign each route its exact desktop column width (`380` / `720` / `800` / `860` / `1000` / `1040px`) and pick its layout archetype from [proportions-and-layouts.md](./proportions-and-layouts.md).
5. **Real-World Data Envelope**: Define realistic max title length, long body text length (2,000–3,000+ chars with Markdown tables & code blocks), high item count (50–200 items), and empty/sparse period behavior so layouts never break when real content arrives.
6. **Signature Craft Moment**: Pick 1–2 genuine tactile details (e.g., Things 3 goal rings, 12-mood living icons from `resources/moons-v4.json`, interactive 28-day dot-matrix sparkline, sticky blurred editor footer, or keyboard flashcards) instead of cluttering every screen.

---

## 2. Objective Briefing Template for Delegating to Codex / Another Agent

When delegating visual implementation or polish to another coding agent (who may live in a different directory/environment):
- **State exact requirements, reference aesthetics, tokens, and objective acceptance bars** — do NOT micromanage *how* the agent reads files or researches.
- Keep tone objective, crisp, and testable:

```markdown
### 目标与视觉基准
请按以下极简高质感桌面/Web 规范完成/精修界面（参考 Notion、Things 3、Linear、月亮日记的克制美学，杜绝 AI 仪表盘套娃卡片与高饱和标签滥用）：

### 关键规格（硬性约束）
1. **双主题色阶**：暗夜画布 `#121212` / 侧栏 `#171717` / 卡片 `#1F1F1F`；浅色 Notion 暖白画布 `#F9F8F6` / 侧栏 `#F3F2EF` / 卡片 `#FFFFFF`。95% 保持单色克制，强调色仅用于 <明确指定 1–3 处>。主题切换使用纯图标旋转按钮，不附带文字标签。
2. **桌面比例**：正文 `14.5px`，H1 `28px (-0.03em)`，主控件 `36–38px`；按页面密度分配列宽（表单/日历 `800px`、笔记/检索 `860px`、双栏文档 `1040px`、设置 `720px`、登录 `380px`）。
3. **布局与防溢出**：无外层托盘套内层卡片；超过 8 个分类时桌面端改用左侧吸顶可折叠目录树（`288px`），严禁 3 行胶囊墙；长文阅读区锁定 `grid-template-columns: minmax(0, 1fr); min-width: 0;` 防止宽表格撑破布局。
4. **交互与中文输入法**：克制阻尼弹簧反馈（`stiffness 320–420, damping 28–32`），所有快捷键必须校验 `!isComposing && keyCode !== 229` 并避让输入框。

### 客观验收标准
- 零编译警告、零控制台报错、零失败网络请求、零硬编码内联样式（如适用）。
- 提供 `1440×900`（暗/亮双主题）、`1280×800`、`980×800`（宽表格检查）与 `390×844`（移动端零横向溢出）实机渲染截图。
- 原有业务功能与持久化数据 100% 保留。
```

---

## 3. Mandatory 4-Viewport × Dual-Theme Visual QA Matrix

Never declare a UI "done" after `npm run build` succeeds. Always seed an **isolated preview database** (with realistic long Markdown + tables + code blocks + multi-month sparse records) and verify every box:

| Viewport | Theme | Must-Pass Visual & Interactive Checks |
| :--- | :--- | :--- |
| **`1440×900`** | Dark (`#121212`) | Proportions feel grounded; 95% monochrome check; collapsed rail icon axis spread `< 0.5px` across all `<a>` & `<button>` items (`0px` BrandMark morph drift); both `月历` (all 31 days + live right detail) and `全年` (stats + heatmap + 2-col trends) fit 100% above the fold; `/` focus (no stray `/`) + 2-stage `Escape` clear→blur; zero overlapping floating pills |
| **`1440×900`** | Light (`#F9F8F6`) | Warm paper contrast feels printed; dedicated light illustration & orbit brass palette; simultaneous cross-rotate theme toggle; custom `<select>` shows ONLY ONE chevron (no double arrow `▼ ⌄`); collapsed rail tooltip & inset focus ring stay crisp |
| **`1280×800`** | Dark | Laptop viewport balance; `scrollWidth <= innerWidth`; 2-column studios (`1040px`) fit cleanly with `236px` sidebar |
| **`980×800`** | Dark | Narrow desktop stress test: wide Markdown tables and `<pre>` blocks scroll horizontally INSIDE the document column without pushing or clipping top-right action buttons (`编辑 / 归档 / 删除`) |
| **`390×844`** | Dark / Light | `scrollWidth <= innerWidth` on every route; mobile bottom dock active highlight aligns dead-center on active tab; modal pickers open as clean bottom sheets; horizontal stage pills auto-scroll active item into view |

### Mandatory Screenshot Eye-Check (Second-Pass Polish Rule)
Always open and visually inspect every captured PNG directly (never rely solely on automated pass/fail scripts). Specifically hunt for:
- Mixed Chinese characters inside `.mono` font causing uneven spacing (and rolling digits using `1ch` width)
- Raw browser date/select icons leaking through (specifically Chromium double-arrow `▼ ⌄` on `<select>`)
- Off-axis `<button>` vs `<a>` icons or clipped `:focus-visible` rings in a `60px` collapsed rail
- Large-icon calendar cut off mid-month below a stacked annual heatmap
- Active nav pill drift/bleed across breakpoints
- Top-right buttons clipped at narrow desktop width
- Modal close blocking immediate keyboard shortcuts or `/` leaking a literal slash into search
- Empty current period hiding existing historical data

Fix **every** flaw in a dedicated second polish pass, rebuild, and capture confirmation screenshots before moving to release.

---

## 4. Production Release Safety Checklist (Zero-Data-Loss Deploy)

When deploying a redesigned web app to a live Linux/ECS server with existing user data:

1. **Cleanup Local Preview Artifacts**: Delete any temporary `output/redesign/preview.sqlite` and run a clean production build.
2. **Exclude Runtime Data from Release Tarball**: Never bundle `node_modules/`, `data/*.sqlite`, `output/`, `.git/`, or local logs into the release archive.
3. **Pre-Deploy Official Backup & Row Audit**:
   - Trigger the server's official backup service (e.g., `systemctl start <app>-backup.service`) and confirm the fresh timestamped backup exists.
   - Record `PRAGMA quick_check` (`ok`) and exact `COUNT(*)` for every table in the production SQLite DB before touching anything.
4. **Atomic Versioned Release**:
   - Inspect `/opt/<app>/current/data/` BEFORE staging so any static read-only runtime assets (e.g., `vocabulary.sqlite`) are explicitly copied alongside `node_modules/` into the new release.
   - Extract into `/opt/<app>/releases/<UTC-timestamp>-<slug>/`, normalize ownership (`chown -R root:root`), and enforce `chmod 755` on directories + `chmod -R a+rX` so the unprivileged service user can read all assets cleanly.
   - On Windows → WSL SSH deployments, strip CRLF before piping multi-line remote scripts (`tr -d '\r' | bash -s`) so `EOF` markers and trailing path arguments never break on `\r`.
   - Reuse runtime dependencies (`node_modules/`, read-only dictionaries) cleanly without overwriting `/var/lib/<app>/` production DB or `/etc/<app>/` auth configs.
   - Atomically switch symlink (`ln -sfn <new-release> /opt/<app>/current`), restart `systemd` service, and **preserve at least one known-good historical rollback release**.
5. **Post-Deploy Parity & Live Browser Check**:
   - Confirm `systemctl is-active <app>.service` == `active`.
   - Confirm `PRAGMA quick_check` == `ok` and **100% identical row counts** across every DB table before vs after.
   - Verify live `https://.../` in browser across Dark, Light, and `390×844` Mobile (HTTP 200 on all assets, 0 console errors, authentication boundary intact without signing in).
