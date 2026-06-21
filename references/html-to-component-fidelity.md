# Runnable HTML → Component Ultra-High-Fidelity Mode

Use this when the source is a **runnable HTML file** (with inline/linked CSS) and the target is a framework component (React/Vue/Svelte/Tailwind/etc.) that must reproduce the source **pixel-for-pixel**.

This mode is stricter than the general workflow. Its one rule:

> **Mechanical 1:1 mapping. The source HTML is the only truth. No "optimization" is allowed.**

"Optimization" includes snapping exact values to framework scale buckets, flattening DOM for cleaner code, or substituting framework defaults for source values. All of these silently destroy fidelity.

## What Actually Breaks Fidelity (Read First)

Capable models already tend to emit exact arbitrary values (`w-[184px]`) on their own, so the value-snapping rule below is mostly **insurance** — it matters on weaker models, long files, and under time pressure. The two parts that catch real, silent fidelity bugs even on strong models are:

1. **Layer 3 environment isolation** — `box-sizing`, rem baseline, and font-family. A component transplanted into a project with a different global model overflows or rescales in ways that pass a casual glance. This is the most common silent break; do Layer 3 even when the rest looks done.
2. **The Self-Diff Report** — forces you to surface dropped properties, merged nodes, and invalid/missing source values (e.g. a malformed color that will not render) instead of shipping them silently. A fidelity claim without this report is unverified.

Spend your attention budget there first.

## Priority Override (Insurance Rule)

This mode **overrides** the base skill's source-priority list. In the base skill, an existing project token may be reused "when it matches the source." Here:

- Reuse a project token **only when its value is _exactly equal_ to the source value**.
- If the project token is merely *close* (e.g. token `space-12` = 48px, source = 46px), **do not use it** — emit the exact value via arbitrary-value syntax or inline style.
- Never round to the framework's spacing/size scale.

Example of the forbidden move:

```
source: width: 184px;
WRONG:  class="w-48"          // 192px — silent 8px drift
RIGHT:  class="w-[184px]"     // arbitrary value, exact
RIGHT:  style="width:184px"   // inline, exact
```

## Execute In 4 Layers (Do Not Cross Layers)

### Layer 1 — DOM Structure & Hierarchy

- **Do not flatten or merge by default.** As many nesting levels as the source has, the component has. Merging nested `<div>`s "for cleanliness" breaks flex/grid parent-child resolution.
- **Merging is allowed only as an audited exception:** if you collapse a wrapper, you must prove it changes no layout and list it in the Merge Ledger (see Diff report). Default is no merge.
- **Preserve semantics.** Keep `<ul>/<li>`, `<svg>`, `<button>`, `<table>` etc. as-is. Do not downgrade semantic tags to `<div>`.

### Layer 2 — Absolute Style Lock

Copy values **verbatim**, with their original unit:

- **Spacing & size:** `margin`, `padding`, `gap`, `width`, `height` — keep original `px`/`rem`/`%`.
- **Typography baseline:** `font-size`, `font-weight`, `line-height`, `letter-spacing`. For `line-height`, copy the form exactly — unitless number (`1.5`) stays unitless; `px` stays `px`. Do not convert between them.
- **Color & effects:** `color`, `background`, `border`, `box-shadow`, `border-radius` — HEX/RGBA copied character-for-character.
- **Stacking & position:** `z-index` and `position: absolute/relative/fixed/sticky` mapped as-is, with the same offsets.

### Layer 3 — Implicit Dependencies & Environment Isolation

The transplanted component runs inside a project whose global styles differ from the source page. Neutralize that:

- **Box model:** force `border-box` on the root **and all descendants**, not the root alone (`box-sizing` does **not** inherit; setting it only on the root leaves children on the project's global model). Scope it, e.g. a wrapper rule `* { box-sizing: border-box }` or Tailwind's preflight (confirm preflight is active).
- **rem baseline:** if the source uses `rem`, find the source's root `font-size` (default 16px; watch for `html{font-size:62.5%}` → 10px). If the project's root `font-size` differs, **every rem rescales** and produces hard-to-spot proportional drift. Either pin the rem baseline for the component or convert source `rem` → fixed `px` at extraction time.
- **Font family:** extract `font-family` from the source `<style>`/`body`. If the project's global font differs, **explicitly override it on the component root** — never inherit the project font.
- **Reset/normalize penetration:** if the source relies on a specific reset (margins, list-style, default border), reproduce those rules *inside* the component. Do not assume the host environment provides them.

### Layer 4 — States & Motion (Full Migration)

- **Pseudo-classes / pseudo-elements:** migrate every `:hover`, `:focus`, `:active`, `:before`, `:after`. Map to `hover:[...]`/`focus:[...]` or an equivalent CSS-in-JS block. Do not drop them as "polish".
- **Keyframes:** extract `@keyframes` from the source `<style>` **verbatim** and bind to the component. Do not approximate with a built-in framework animation class — the timing/curve will not match.
- Preserve `transition`, `animation`, easing, duration, delay, `transform-origin` exactly.

## Required Output: Self-Diff Report

Before presenting the finished component, compare the source CSS/HTML against your generated code and emit this report. This is mandatory for this mode (it operationalizes the base skill's drift-fixing step).

```text
## Fidelity Diff Report

### Dropped Ledger
(CSS properties / tags present in source but NOT implemented)
- <property/tag> @ <selector> — reason
- ... or: "No drops."

### Merge Ledger
(source nesting levels collapsed into fewer in the component)
- <source path> → <component path> — proof it changed no layout
- ... or: "No merges."

### Environment Risks
(fonts / rem baseline / external assets that may differ or be missing in the project)
- <font/asset/baseline> — risk
- ... or: "No environment risks."
```

If any ledger is non-empty, surface it to the user before claiming fidelity — a silent drop is a dishonest fidelity claim.

## Ghost-Overlay Verification (Strongest Check)

When a screenshot still "looks off" and you cannot name why, build a throwaway test page:

1. Put the **source screenshot as a background image at `opacity: 0.5`**.
2. Absolutely-position your generated component **on top of it**, same origin.
3. Inspect region by region and answer: *which properties need micro-adjustment for the component to register exactly onto the background?*

This forces discovery of numeric deltas (a 2px gap, a 1px border, a font-weight off by 100) that side-by-side glancing misses. Feed the resulting delta list back into the Layer 2 lock.

## Working Tip: Feed In Blocks

For long source HTML, do not convert it all at once. Convert one region (e.g. Header) under these rules, verify with screenshot/ghost-overlay, then move to the next (Body). Smaller blocks keep the 1:1 lock honest and make drift localizable.
