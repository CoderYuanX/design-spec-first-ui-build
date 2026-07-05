<div align="center">

# 🎯 Design Spec First UI Build

**A Claude / agent skill that stops UI work from drifting away from the design.**

*Make the design **measurable** before you make the code.*

[![Skill](https://img.shields.io/badge/type-agent_skill-7C3AED)](#)
[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-D97757)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](#-license)

**English** · [简体中文](README.zh-CN.md)

</div>

---

## The problem

You hand an agent a screenshot, a Figma frame, or an exported HTML file and say *"build this."* What you get back **looks roughly right** — and then you spend the next hour saying *"it's not quite like the mockup,"* *"the spacing is off,"* *"make it higher fidelity"* while the result keeps drifting. Each fix is a guess, nothing is measured, and you can never tell **which layer** is wrong.

The root cause is always the same: **the agent jumped straight from pixels to code** without ever turning the design into explicit, checkable values.

## The fix

This skill enforces one rule:

> ### Make the design measurable before making the code.

It inserts a disciplined pipeline between *"here's the design"* and *"here's the code"*:

```
confirm the source  →  grade & extract values  →  write a design spec
        →  confirm scope  →  implement in layers  →  verify with screenshots
        →  fix drift one layer at a time
```

Every value is traced to where it came from (`HTML computed style`, `Figma dev mode`, `screenshot INFERRED`), motion and interaction are treated as first-class requirements (not last-minute polish), and a successful compile is **never** accepted as proof of visual correctness.

---

## ✨ What you get

| Capability | What it does |
|---|---|
| 🔒 **Source-of-truth lock** | Forces you to name *one* primary design source before any code — no silently guessing between three mockups. |
| 📐 **File-backed design spec** | Layout, tokens, components, states, motion, interaction, content rules, risk register, acceptance checks — saved as the development contract, not left in chat. |
| 🧬 **Source-native extraction** | Pulls real values per source type (HTML/CSS, Figma dev mode, screenshot, prototype) instead of eyeballing. Inferred values are labelled. |
| 🧾 **Spec-driven implementation** | Requires every later code pass to reopen the spec file, map changes to spec sections, and update the spec before coding new or changed requirements. |
| 🧩 **Modular implementation contract** | Separates presentation, state, service/provider, and composition boundaries so modules can be tested independently. |
| 🪚 **Step-by-step project slicing** | Requires a project map, dependency direction, and testable implementation slices before broad UI edits. |
| 🖥️ **Cross-platform UI fidelity** | Applies the same source-first process to web, desktop, iOS, Android, Flutter, React Native, SwiftUI, Compose, and QML. |
| 🎬 **Motion & interaction as first-class** | Trigger, start/end, easing, duration, transform-origin, focus order, dismissal — captured before coding, not bolted on after. |
| ✨ **Product-grade liveness layer** | When the source is a static screenshot/mockup, treats its silence as *underspecified*, not "no motion / no states" — applies a confirmable baseline (full state set, micro-interactions, scroll design, depth, real content, adaptation, performance) so the build runs like a product, not a screenshot. Business modules and real data stay confirm-first (see below). |
| 🪜 **Layered implementation & verification** | Token → layout → component → state → motion. Verify after each layer so drift is always isolated to one place. |
| 🔁 **Drift-fixing loop** | Prioritized, evidence-backed diff list classified by layer. Stop-and-ask after 3 failed loops instead of flailing. |
| 📱 **No-live-preview mode** | Text-based progress + region diff reports for channels (e.g. WeChat) where the user can't see a local render. |
| 🎯 **Ultra-fidelity HTML→component mode** | A strict sub-mode for converting **runnable HTML** into framework components **pixel-for-pixel** (see below). |
| 📋 **Complete element inventory** | Enumerates *every* layout-bearing element (box model + tokens), records spacing as relationships between elements, and tokenizes uniform heights/spacing — so they stay uniform in the build instead of drifting a pixel at a time. |

---

## 🎯 Highlight: Runnable HTML → Component, pixel-for-pixel

When the source is a **runnable HTML file** and you need a React/Vue/Svelte/Tailwind component that reproduces it **exactly**, the skill switches into a stricter mode ([`references/html-to-component-fidelity.md`](references/html-to-component-fidelity.md)).

One rule: **mechanical 1:1 mapping — the source HTML is the only truth, no "optimization" allowed.**

- **No scale-snapping** — `width: 184px` becomes `w-[184px]`, never `w-48`. Exact value or nothing.
- **4-layer conversion** — DOM hierarchy → absolute style lock → environment isolation → states/motion, no cross-layer shortcuts.
- **Environment isolation** (the part that silently breaks fidelity even on strong models):
  - force `box-sizing: border-box` on root **and all descendants** (it doesn't inherit);
  - pin the **rem baseline** (a source `html{font-size:62.5%}` will rescale every `rem` in a project with a different root);
  - explicitly override `font-family` so the component doesn't inherit the host font.
- **Verbatim `@keyframes`** — extracted exactly, never approximated with a built-in framework animation.
- **Mandatory Self-Diff Report** — *Dropped Ledger / Merge Ledger / Environment Risks*. A silent drop (e.g. an invalid color that won't render) is treated as a **dishonest fidelity claim**.
- **Ghost-overlay check** — overlay your component on the source screenshot at `opacity: 0.5` to surface sub-pixel deltas a side-by-side glance misses.

> This mode was validated with a real RED→GREEN test: a baseline agent silently dropped `box-sizing` (overflow bug) and shipped an invalid border with no warning; with the rules, both were caught and reported.

---

## ✨ Highlight: Static source → product grade, not a screenshot

A faithful build of a **static screenshot** rebuilds exactly one thing: the resting, happy-path, default-state, motionless frame. Real product screens are the other 90% the frame couldn't carry. When the source is static or thin, the skill treats its silence as **underspecified, not a spec for "one state, no motion, happy path only"** ([`references/product-liveness.md`](references/product-liveness.md)).

It fills that gap **honestly** across 12 dimensions — state design, micro-interactions, real content density, scroll design, depth/layering, business atmosphere, detail polish, edge cases, adaptation, performance, token system, and per-stack motion-library choice — split by risk:

- **Conventional baseline is applied and reported, not gated** — the full state set (loading/skeleton, empty, error+retry, pressed, selected, disabled), micro-interactions (press-back, stagger entrance, tab slide, modal, toast), scroll behavior (sticky, lazy-load, reveal), depth (layered shadows, radius scale, frosted bars), adaptation (responsive, safe-area, **dark mode**), and performance (skeletons, lazy images, transform/opacity-only). A *"just build it"* instruction is honored — it doesn't stall on approving standard micro-interactions.
- **Structural / business decisions stay confirm-first** — what "add to cart" *does*, where a tap navigates, which business modules exist (coupons, countdown, live, ranking), and the real data source/shape are **never invented** from a single frame.
- **Fidelity is preserved** — any value, motion, or state the source *does* specify is reproduced exactly and never overwritten by the baseline.
- Ships with named easing/duration tokens, a **15-point product-grade self-check**, and a ready-made product-grade prompt.

> Validated RED→GREEN: baseline agents gated everything behind blocking questions and shipped a flat resting UI; with the branch, agents apply the baseline, pick a motion approach with a trade-off, and flag structural/business items instead of inventing them.

---

## 📦 Installation

This is an [agent skill](https://agentskills.io). Drop the folder where your runtime discovers skills.

### Claude Code

```bash
# Personal skills directory
git clone git@github.com:CoderYuanX/design-spec-first-ui-build.git \
  ~/.claude/skills/design-spec-first-ui-build
```

Restart Claude Code (or start a new session). The skill auto-discovers from its `SKILL.md` frontmatter.

### Other runtimes

Codex, Copilot CLI, and Gemini CLI also recognize the cross-runtime alias `~/.agents/skills/`:

```bash
git clone git@github.com:CoderYuanX/design-spec-first-ui-build.git \
  ~/.agents/skills/design-spec-first-ui-build
```

---

## 🚀 Usage

Just work normally. The skill triggers when you give an agent a visual source and ask it to build, align, polish, or fix a UI to match — e.g.:

- *"Build this component from `design.html`."*
- *"It doesn't look like the screenshot — make it pixel-accurate."*
- *"Convert this exported HTML into a React + Tailwind component."*
- *"The prototype keeps drifting, get it to high fidelity."*
- *"Make the same Figma screen work on iOS, Android, and desktop without mixing service logic into the UI."*

The agent will confirm the source, write a file-backed spec, confirm scope, implement in layers from that spec file, and verify with screenshots — surfacing remaining gaps honestly instead of claiming done.

### When it does **not** apply

- Backend / data-logic / copy-only work, or a one-off style tweak.
- "Invent a brand-new style from this inspiration" — design the style first, *then* use this skill to reproduce the confirmed design.
- The user explicitly says fidelity doesn't matter.

---

## 🗂 Repository structure

```
design-spec-first-ui-build/
├── SKILL.md                                  # Main workflow (the skill itself)
├── README.md                                 # You are here
├── templates/
│   └── design-spec-template.md               # Fill-in spec for full-scope work
└── references/
    ├── visual-fidelity-checklist.md          # Post-implementation / polish checklist
    ├── product-liveness.md                   # Static source → product-grade liveness kit
    ├── html-to-component-fidelity.md         # Ultra-fidelity HTML→component mode
    ├── cross-platform-ui-fidelity.md         # Platform translation and verification rules
    ├── mobile-native-fidelity.md             # iOS/Android/Flutter/React Native fidelity rules
    └── qml-desktop-fidelity.md               # Qt/QML and desktop overlay fidelity rules
```

---

## 💡 Useful prompts (bundled in the skill)

- **Extract a design spec** from a source without writing code yet.
- **Compare** a current screenshot against the target and produce a layered diff list.
- **Implement** only the confirmed spec, changing tokens and components in layers.

Full text lives in [`SKILL.md`](SKILL.md).

---

## 🤝 Contributing

Issues and PRs welcome — especially: new source-type extraction recipes, framework-specific fidelity notes, and additional checklist items. This skill is authored test-first (RED→GREEN→REFACTOR); if you tighten a rule, a short note on the failure it prevents is appreciated.

## 📄 License

MIT — see [LICENSE](LICENSE). Use it, fork it, ship it.
