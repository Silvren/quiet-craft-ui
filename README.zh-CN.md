# quiet-craft-ui（静谧工艺 UI 设计与动效 Agent Skill）

**一套面向 Claude Code、OpenAI Codex、Cursor、Windsurf、GitHub Copilot 与 Google Antigravity 的反 AI 味极简 UI 设计、物理动效与实机视觉验收 Skill（兼容 `agentskills.io` 开放规范）。**

[在线主页](https://silvren.github.io/quiet-craft-ui/) · [English](./README.md) · [简体中文](./README.zh-CN.md) · [SKILL.md](./SKILL.md) · [llms.txt](./llms.txt) · [llms-full.txt](./llms-full.txt) · [更新日志](./CHANGELOG.md)

> **一句话定位**：`quiet-craft-ui` 将 **月亮日记暗夜（`#121212`）**、**Notion 纸白（`#F9F8F6`）**、**Things 3**、**Linear**、**Bear** 与 **Apple 原生应用** 的高质感工艺沉淀为 AI 编码助手可直接执行的 6 阶段规范——内含 **28 条反 AI 味否决级红线**、**GPU 独立层 120fps 悬浮变形侧栏**、**品牌化微缩进度仪（月轨星仪范式）**、**时间尺度分焦双栏回顾页**、**中文输入法（IME）安全快捷键** 与 **四视口双主题截图闭环验收**。

<p align="center">
  <img src="./assets/theme-preview.svg" alt="Quiet Craft UI 双主题色阶、悬浮变形侧栏与月轨星仪预览" width="880" />
</p>

---

## 它解决什么痛点？

AI 写前端时最容易出现一眼廉价的“AI 仪表盘味”：灰底套白卡再套子卡的套娃结构、高饱和紫蓝标签满屏飞、桌面大屏上浮着一块 `720px` 的迷你小窗、侧栏收折引发整页卡顿重排、`mode="wait"` 切页发涩、以及中文拼音输入法按回车/快捷键误触发。

`quiet-craft-ui` 不讲空泛的“请做得高级一点”，而是直接给出**精确到色号的暗/亮独立色阶、按信息密度分档的桌面宽幅矩阵、经过阻尼校准的弹簧参数、28 条零容忍红线与强制实机截图二轮精修流程**。

---

## 快速安装

### 1. 一键通用安装（推荐，`npx skills`）

兼容 Claude Code、Codex、Cursor、Windsurf、GitHub Copilot 等所有遵循 [agentskills.io](https://agentskills.io) 标准的 Agent：

```bash
npx skills add Silvren/quiet-craft-ui
```

### 2. Google Antigravity

```bash
# macOS / Linux
git clone https://github.com/Silvren/quiet-craft-ui.git ~/.gemini/config/skills/quiet-craft-ui

# Windows (PowerShell)
git clone https://github.com/Silvren/quiet-craft-ui.git "$HOME\.gemini\config\skills\quiet-craft-ui"
```

### 3. Claude Code / Codex / Cursor 手动接入

```bash
# Claude Code 全局安装
git clone https://github.com/Silvren/quiet-craft-ui.git ~/.claude/skills/quiet-craft-ui

# 项目级共享（放入仓库 .agents/skills/）
git clone https://github.com/Silvren/quiet-craft-ui.git .agents/skills/quiet-craft-ui
```

### 4. 免安装直接喂给任意 AI（`llms.txt` / GEO）

- 索引入口：`https://raw.githubusercontent.com/Silvren/quiet-craft-ui/main/llms.txt`
- 单文件全量规范：`https://raw.githubusercontent.com/Silvren/quiet-craft-ui/main/llms-full.txt`

---

## 核心规范一览

1. **无边框画布与 95% 单色克制**：主画布直接落在 `#121212`（暗夜）与 `#F9F8F6`（Notion 暖纸白），主按钮、侧栏激活态与分隔线严格单色，强调色仅保留给 ≤5% 的视觉焦点（情感图标、今日高亮、热图强度、星轨进度弧），且浅色模式拥有独立暖棕/复古黄铜金调色板。
2. **上下文感知桌面比例**：按场景匹配列宽——登录/聚焦弹窗 `380px`、设置 `720px`、单列任务纸 `800px`、笔记/词典 `860px`、时间尺度回顾台 `1000px`、双栏文档/课程目录 `1040px`。
3. **GPU 独立悬浮变形侧栏（`236px ↔ 60px`）**：采用 `position: fixed` + `contain: layout style` 隔离整页重排；`0px` 锁定图标中轴（杜绝 `<a>`/`<button>` 默认内边距偏移）；定宽窗帘模糊消融；单节点常驻 BrandMark + FLIP 滑移底部工具组；收折态单节点共享弹簧浮签附带 `<kbd>` 快捷键徽章。
4. **品牌化微缩进度仪（告别敷衍 2px 灰条）**：以「月轨星仪」为例，32px 天文刻度环 + 暖金进度弧 + 实时轨道发光星点 + 今日状态月牙核，展开态配 13 阶段真实星轨微点阵与 `1ch` 滚轮数字计数器，收折态原地保留为表盘级微组件。
5. **时间尺度分焦回顾页（一屏零截断）**：禁止将 52 周热图硬叠在 46px 大图标月历上方，也禁止将 52 周热图竖排成 `7.4:1` 细长条；拆分为同宽 `1000px` 的 **`月历`**（左整月全露 + 右常驻即时详情）与 **`全年`**（5 指标 + 15px 节奏点阵 + 左右双列趋势图），两页均 100% 首屏完整呈现。
6. **零滞涩动效与中文输入法安全**：壳体弹簧 $\zeta \approx 0.81$（`stiffness: 380, damping: 30, mass: 0.9`），废除路由与主题图标的 `mode="wait"` 卡顿等待；所有快捷键均守卫 `!isComposing && keyCode !== 229`，包含 `/` 防误输入斜杠、`Escape` 两段清空失焦与弹窗关闭帧 0 清除 `role="dialog"`。

---

## 目录结构（渐进披露）

| 文件 | 用途 |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | 主技能入口（6 阶段冷启动到上线总流程，支持直接开发与指导 Codex 双模式） |
| [`references/tokens-and-themes.md`](./references/tokens-and-themes.md) | 暗/亮双主题色阶、浮岛与星轨仪令牌、12 阶热图与中英混排字距规范 |
| [`references/proportions-and-layouts.md`](./references/proportions-and-layouts.md) | 桌面/移动端比例矩阵、6 套无边框布局原型（含时间尺度分焦回顾台）与防表格撑破守卫 |
| [`references/floating-morph-sidebar.md`](./references/floating-morph-sidebar.md) | 悬浮变形侧栏、锁定中轴、共享弹簧浮签与微缩进度仪完整实现蓝图 |
| [`references/motion-and-interaction.md`](./references/motion-and-interaction.md) | 物理弹簧参数、零等待切页、同步交错主题钮、黄金比例微动效与中文 IME 键盘规范 |
| [`references/anti-ai-redlines.md`](./references/anti-ai-redlines.md) | 28 条反 AI 味与实机避坑红线（含 Chromium `<select>` 双箭头修复等） |
| [`references/cold-start-and-qa.md`](./references/cold-start-and-qa.md) | 5 分钟冷启动清单、Codex 协作提示词模板、四视口双主题截图验收与零数据丢失发版规范 |
| [`resources/moons-v4.json`](./resources/moons-v4.json) | 可选 12 态双主题月亮矢量路径与微动作关键帧资源包 |

---

## 开源协议

MIT © [Silvren](https://github.com/Silvren)
