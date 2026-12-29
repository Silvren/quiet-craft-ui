# Repository Orientation for AI Agents

This repository packages the **`quiet-craft-ui`** Agent Skill following the open [Agent Skills](https://agentskills.io) specification.

## Structure

- `SKILL.md` — Primary skill manifest (YAML frontmatter + concise 6-phase workflow). Keep lean for progressive disclosure.
- `references/` — On-demand technical specifications loaded only when needed:
  - `tokens-and-themes.md` — Moon Diary Dark (`#121212`) & Notion Paper Light (`#F9F8F6`) ramps, floating island tokens, 95% monochrome rule, CJK-Latin kerning.
  - `proportions-and-layouts.md` — Desktop measure matrix (`380 / 720 / 800 / 860 / 1000 / 1040px`) and 6 borderless layout archetypes (including the Time-Horizon Split Review Studio).
  - `floating-morph-sidebar.md` — GPU-decoupled `236px ↔ 60px` floating morphing sidebar, `0px` locked icon axis, shared spring tooltip, and brand-native progress micro-instruments.
  - `motion-and-interaction.md` — Calibrated $\zeta \approx 0.81\text{–}0.85$ springs, zero-wait Frame-0 transitions, `mode="popLayout"` cross-rotating theme toggle, golden-ratio ambient gestures, and Chinese IME-safe keyboard guards.
  - `anti-ai-redlines.md` — 28 veto-level aesthetic, CSS, motion, and accessibility regression guardrails.
  - `cold-start-and-qa.md` — Cold-start kickoff checklist, Codex/agent briefing template, 4-viewport visual QA matrix, and zero-data-loss production rollout checklist.
- `resources/moons-v4.json` — Optional 12-mood dual-theme vector & micro-gesture asset pack.
- `llms.txt` & `llms-full.txt` — Standardized LLM discovery index and single-file full digest.

## Editing Rules

1. Keep `SKILL.md` concise (~100–130 lines); place deep tables, CSS patterns, and formulas inside `references/`.
2. Whenever you edit `SKILL.md` or any file in `references/`, keep `llms.txt`, `llms-full.txt`, and `CHANGELOG.md` synchronized.
3. Verify every relative link inside `SKILL.md` resolves to an existing file before committing.
