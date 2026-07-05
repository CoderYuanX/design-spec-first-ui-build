---
name: design-spec-first-ui-build
description: Use when a UI must be built or aligned from a visual source such as a prototype, screenshot, Figma frame, or HTML export. Does NOT apply to backend work, copy-only changes, or one-off style tweaks.
---

# Design Spec First UI Build

> 中文说明 / Chinese guide: [README.zh-CN.md](README.zh-CN.md)

## Overview

When a UI must match a prototype, do not jump straight from screenshot or HTML to code. First convert the visual source into an explicit design specification, confirm behavior and motion, then implement against that spec and verify with screenshots.

The core rule: **make the design measurable before making the code.**

## When To Use

Use this skill when the user provides or references a visual source and wants a UI implemented, aligned, polished, or corrected to match it:

- Prototype image, screenshot, mockup, Figma frame, HTML design file, product page, design export, or app screen.
- User says the result "doesn't look like the screenshot", "isn't as good as the prototype", "keeps drifting", needs "higher fidelity", or needs "pixel-level polish".
- A frontend needs layout, tokens, states, motion, or interactions aligned to a source of truth.
- A web, desktop, mobile, native, or cross-platform UI needs the same visual source reproduced across stacks.

Do not use when:

- The task is backend, data logic, copy-only, or a one-off property tweak.
- The user gives only an inspiration reference and wants a new style invented. Use a UI design skill first, then use this skill to build the confirmed design.
- The user explicitly says fidelity does not matter.

## Relationship With Other Design Skills

This skill is for **reproduction**. When the visual source specifies a value, that value wins.

Priority order:

1. Source values from HTML/Figma/CSS/screenshots.
2. Existing project tokens and component conventions, when they match the source.
3. General UI/design skills, only for inferred or missing values.
4. AI defaults, only as a last resort.

If another design skill conflicts with the source, follow the source.

## Required Workflow

### 0. Confirm The Design Source

Before anything else, lock down *which* source is the source of truth. Do not assume one exists or pick one silently.

- **No source given:** if the user references a design but did not attach or name a file, screenshot, link, or path, stop and ask for it. Do not invent a source or proceed from memory of an earlier image.
- **Multiple candidates:** if more than one plausible source exists (e.g. a spec doc plus screenshots plus an HTML export, or several mockups in the repo), ask the user to name the primary source. Do not arbitrate by guessing.
- **Ambiguous target:** if the source covers more than the user wants changed, confirm which screen/component/region is in scope.

Once confirmed, state it back in one line before continuing, e.g.:

> Using `design-source.html` as the primary source of truth for `TargetModule`. Starting source grading.

Only skip this step when the user has already pointed to exactly one unambiguous source in this conversation, or has explicitly said to proceed with whatever you can find.

### 1. Gather And Grade Design Sources

Find the highest-fidelity available source before editing code:

- Original HTML/design export when available.
- Figma/dev-mode values if available.
- Screenshots for target and current implementation.
- Existing component files, design tokens, CSS, QML, SwiftUI, Flutter theme files, or Tailwind config.
- Product requirements that define states or interactions.

If both a bundled HTML and an unbundled source exist, prefer the unbundled source for extracting CSS and structure. Treat screenshots as visual evidence, not as the only source of truth.

Record source quality:

- **High:** source has explicit values or clean screenshots for required states.
- **Medium:** source is visible but some dimensions, states, or effects must be inferred.
- **Low:** source is blurry, cropped, outdated, angled, incomplete, or only a style reference.

For medium/low quality sources, mark inferred values clearly and list missing states. Ask for better source material when fidelity claims would otherwise be dishonest.

### 2. Choose Full, Fast, Or Lightweight Spec

Use the full template for page-level, component-system, animation-heavy, or high-fidelity work. When the source is static or thin but the result must feel like a shipped product rather than a print-like screenshot, this is full-template work — author a Liveness section (see 3b and `references/product-liveness.md`), never the fast path.

Use the fast path only when all are true:

- One component or one visual property changes.
- No motion, interaction, responsive behavior, or state logic changes.
- The source value is explicit or the user has clearly accepted approximation.

Fast path output is a 3-5 line inline spec:

- Source used.
- Target element.
- Values to preserve or change.
- Verification check.

Do not use the fast path for multi-component layout, animation, interaction logic, hover/active/error states, or anything the user described as needing high fidelity. Use the full template instead.

### 3. Produce A Design Spec Before Code

Before implementation, write a design spec. It must include:

- **Layout:** viewport, container sizes, grid/flex structure, alignment, spacing, fixed vs responsive dimensions.
- **Design tokens:** colors, gradients, typography, radius, borders, shadows, opacity, blur, z-index/layering.
- **Existing status:** which current tokens/components already match, which should be preserved, which must be overridden.
- **Components:** a complete element inventory (every layout-bearing element, not just headline components — see 3a-bis), parent/children relationships, per-element box model, internal spacing, inter-element gaps, text hierarchy, icons, controls.
- **States:** empty, loading, hover, active, selected, disabled, error, success, collapsed/expanded, dark/light when relevant.
- **Motion:** transitions, easing, duration, transform origin, morph behavior, reduced-motion fallback.
- **Interaction logic:** user actions, navigation, focus behavior, keyboard shortcuts, click targets, modal/overlay behavior.
- **Data/content rules:** truncation, wrapping, overflow, max lengths, fallback content, localization-sensitive text.
- **Risk register:** inferred values, missing states, and items requiring screenshot confirmation.
- **Acceptance checks:** what screenshots/tests will prove the implementation matches.

Use precise values when available. If a value must be inferred from a screenshot, label it as inferred.

### 3a. Extract Source Values By Source Type

Use source-native values before visual guessing:

- **HTML/CSS export:** inspect DOM structure, CSS variables, computed styles, media queries, pseudo states, keyframes, transitions, assets, and z-index/layering. Prefer explicit CSS over screenshot estimates. When the source is a runnable HTML file and the target is a framework component at pixel-level fidelity, follow `references/html-to-component-fidelity.md` — it enforces mechanical 1:1 mapping (no snapping to framework scales), layered DOM/style/environment/state migration, and a required self-diff report.
- **Figma/dev mode:** extract frame size, auto-layout direction/gap/padding, constraints, component variants, token names, typography, effects, prototype links, and animation metadata.
- **Screenshot/mockup:** measure visible dimensions, spacing, color samples, hierarchy, and alignment. Mark all numeric values as `INFERRED` unless backed by a source file. Do not invent interaction logic from a static screenshot.
- **Interactive prototype/video:** capture start/end states, trigger, duration, easing, delay, transform origin, and key frames. If only the final state is visible, mark motion as missing.
- **Native/mobile/desktop implementations:** extract platform-native layout primitives and constraints before translating: SwiftUI/UIKit, Jetpack Compose/Android View XML, Flutter widgets, React Native styles, Qt/QML, Electron/Tauri/web shell, WPF/Avalonia, or platform design tokens. Follow the relevant platform reference in `references/` when available.

Every extracted value must say where it came from, for example `HTML computed style`, `Figma dev mode`, `screenshot INFERRED`, or `prototype motion`.

### 3a-bis. Build A Complete Element Inventory

After identifying the source type, enumerate the whole element tree before writing the rest of the spec. The most common cause of "looks roughly right but keeps drifting" is that extraction summarized a few headline components and silently defaulted everything else: a `div` whose height was never recorded, a gap between two cards that was never measured. The model then fills those unmeasured values with its own defaults, and that is exactly where the implementation diverges from the source. An element that is not in the inventory will not be measured, and an unmeasured element is where drift starts.

So measure the whole tree, not the highlights:

- **Enumerate every element, in document/visual order.** For HTML, walk the DOM top to bottom and list every layout-bearing node — containers, rows, cards, list items, text nodes, icons, controls. Do not collapse a nested structure into "a card". A wrapper that seems to exist only for spacing still counts; it usually owns the spacing you are trying to reproduce. For a screenshot/mockup, enumerate every visible box and region the same way.
- **For each element, record its box model and tokens:** width and height (and whether each is fixed, min, max, or content-driven), padding, margin, border, radius, background, text color, font (family/size/weight/line-height), shadow, and opacity. For HTML use computed styles; for screenshots mark values `INFERRED`.
- **Record spacing as relationships between elements, not only per-element values.** Spacing lives *between* elements, so a per-element dump misses it. For each container, capture the gap between its children (flex/grid `gap`, or the `margin` that creates the visual gap) and the padding from the container edge to its first and last child. Write each as a relationship, e.g. "gap between avatar and name = 8px", "row vertical rhythm = 12px".
- **Run a consistency pass and tokenize.** Group elements that should share a value: rows that are the same height, cards with the same dimensions, a repeated spacing step, a single text size used in many places. Assign one token or named value per group instead of copying the number element by element — this is what makes heights and spacing actually uniform in the implementation instead of drifting by a pixel each time. If the source itself is inconsistent (e.g. one row is 1px taller, two "equal" gaps are 11px and 12px), record that explicitly as either a source fact to reproduce or a deliberate normalization — never leave it to chance, or the implementation will silently pick one at random.

Capture this as a table (see the Element Inventory and Spacing Map sections of `templates/design-spec-template.md`) so nothing is skipped. For a large tree, inventory the repeated/primitive elements once as a reusable token group, then list each unique region — you do not need a separate row for the 50th identical list item, but you must state that all 50 share the inventoried values.

The inventory measures what is *present and explicit* in the source. It does not, on its own, catch two other classes of drift, so pair it with these checks rather than treating a full inventory as the whole job:

- **Environment-dependent values.** A value that is correct in the source can render differently once transplanted: `box-sizing: border-box` set via a global `*` selector does not inherit, the `rem` baseline shifts if the host's root `font-size` differs, and `font-family` falls through to the host font unless re-declared. These are not missing from the inventory — they are present and still break. After inventorying, run the environment-isolation pass (box-sizing on root *and* descendants, pinned rem baseline, explicit font-family) from `references/html-to-component-fidelity.md` whenever the target is a framework component.
- **Source values that are present but defective.** A property can be in the inventory yet silently fail to render — an SVG with no `fill`, a malformed color, a referenced font that is never loaded. Recording the value is not enough; flag it. Carry these, plus any element you dropped or any wrapper you merged, into the Self-Diff Report (Dropped / Merge / Environment ledgers) in `references/html-to-component-fidelity.md`. A complete inventory and an honest self-diff are additive: the first proves you measured everything, the second proves nothing was silently lost or will silently misrender.

### 3b. Capture Motion And Interaction

Treat motion and interaction as first-class requirements, not polish at the end.

For motion, record:

- Trigger: hover, press, route change, modal open, drag, scroll, or timer.
- Start/end values: opacity, transform, size, color, blur, position, or clip.
- Timing: duration, delay, easing, stagger, repeat, and reduced-motion fallback.
- Anchor: transform origin, pinned edge, morph source/target, scroll container.

For interaction, record:

- Click/tap behavior, keyboard/focus path, outside-click/escape dismissal, navigation, disabled/loading behavior, and error handling.
- Required states before implementation: default, hover, pressed, focus, selected, disabled, loading, empty, error, success, expanded/collapsed, modal/open.

If any motion or interaction value is missing, ask a focused question or propose a clearly labeled default before coding.

#### When The Source Is Static Or Thin — Build To Product Grade, Not Just The Frame

A static source (screenshot, flat mockup, still HTML export, single default-state frame) reproduces exactly one thing: the resting, happy-path, motionless frame. It is **underspecified, not a specification of "one default state, no motion, happy path only."** The medium could not carry states, motion, scroll behavior, or edge cases — its silence is a gap to fill, not an instruction to ship a dead, print-like page. Treating "the source didn't say" as "ship it flat" is the most common reason a faithful build still feels like an AI static page.

So do not defer this completeness to the end or gate all of it behind a blocking question. Follow `references/product-liveness.md`, which supplies the concrete kit across 12 dimensions — state design, micro-interactions, real content density, scroll design, depth/layering, business atmosphere, detail polish, edge cases, adaptation, performance, token system, and motion-library choice. Core moves:

- **Author a Liveness section up front** in the spec, listing proposed additions as clearly labeled (`PROPOSED — not in source`), with concrete values.
- **Split by risk and gate only the risky half.** The **conventional baseline** — the full state set (loading/skeleton, empty, error+retry, pressed, selected, disabled), micro-interactions (press-back, stagger entrance, tab slide, modal, toast), scroll behavior (sticky, lazy-load, reveal), depth (layered shadows, radius scale, frosted bars), easing tokens, adaptation (responsive, safe-area, dark mode), and performance (skeletons, lazy images, transform/opacity-only) — is platform-standard and low-risk. **Apply it as the default and report what you applied; do not block on it.** **Structural / business decisions** — what "add to cart" *does*, where a tap navigates, whether a gallery swipes, which business modules exist (coupons, countdown, live, ranking), and the real data source/shape — change component structure and data flow; **never invent these.** Ask a focused question or ship the resting UI with a labeled assumption and flag them.
- **Honor a build-it-directly instruction.** If the user said "照着截图做" / "直接实现" / "just build it," apply the conventional baseline and report it — do not stall waiting to approve standard states and micro-interactions. Still surface the structural/business questions.
- **Choose the animation approach deliberately.** Name the target stack, enumerate its realistic options, and pick one with a one-line trade-off (see the per-stack table in `references/product-liveness.md`) — do not reflexively default to one library, and reuse any library already in the project.
- **Fix the flatness, not just the stillness.** Missing depth, placeholder content, and a missing token system read as "static" as much as missing motion: apply layered shadows, a consistent radius/spacing/shadow scale, frosted/blur for floating surfaces, and plausible domain-real content — never Lorem ipsum, gray boxes, repeated identical filler, or "title / description / button" density.
- **Keep it restrained.** Motion should be 克制、高级 (restrained, refined), not flashy — few simultaneous animations, short durations, consistent tokens. A page where everything moves is as wrong as one where nothing does.
- **`prefers-reduced-motion` and dark-mode fallbacks are mandatory** for every animation and surface.
- **Run the 15-point product-grade self-check** in `references/product-liveness.md` before claiming the build is not "static."

This does not weaken fidelity: when the source *does* specify a value, motion, or state, reproduce it exactly (above) and do not overwrite it with these defaults. The liveness kit applies only where the source is silent — which, for a static frame, is almost everything except the visible resting layout. Inventing **business modules or real data** the user never specified is scope invention, not liveness — those stay structural and confirm-first.

### 3c. Persist The Spec As The Development Contract

For full-scope work, the design spec is a project artifact, not a chat-only note. The implementation must be developed from this file after it is created.

Default spec path:

- Use `docs/design-specs/YYYY-MM-DD-<target>.md` when the project has `docs/`.
- Otherwise use `.agent/design-specs/YYYY-MM-DD-<target>.md`.
- If the repo or user forbids persistent artifacts, create a temporary working spec and report its path.

Before editing code, write the extracted source values, inferred values, risk register, implementation plan, and acceptance checks into that file using `templates/design-spec-template.md`.

The spec file is the implementation contract:

- Before each coding pass, reopen the latest spec file and name the sections being implemented.
- Every code change must map to a spec section, acceptance check, or recorded drift item.
- If implementation discovers a missing or wrong requirement, update the spec first, then continue coding from the updated spec.
- Do not replace the spec with chat memory. Chat summaries can explain the work, but the file is the source of truth for subsequent development.

For fast-path changes, an inline 3-5 line spec is allowed only when no code will be edited after the current response. If code will be edited, write a mini spec or append a short entry to the nearest design spec file before changing code.

### 3d. Specify Modular Boundaries And Independent Tests

For non-trivial UI work, the spec must define module boundaries before coding. A faithful UI that is hard to change or test is not finished.

Record:

- **Presentation modules:** visual components, shells, overlays, screens, or widgets. They should receive data through props/models and avoid hidden service calls.
- **State modules:** view models, stores, controllers, reducers, or QML/SwiftUI/Compose state holders. They should be testable without rendering the full app.
- **Service/provider modules:** API clients, device sensors, media/audio, filesystem, database, native bridge, platform permissions, or realtime connections. They should expose narrow interfaces and have mock/fake implementations for tests.
- **Composition boundary:** the one place where modules are wired together.

The spec must list how each module can be tested independently:

- Presentation: visual snapshot, component render, preview, or screenshot state.
- State: unit test with fake inputs and deterministic time.
- Service/provider: contract test or fake-backed integration test.
- Composition: smoke test only; do not put business logic there.

If two modules cannot be tested separately, tighten the interface or explain why the coupling is intentional.

### 3e. Analyze The Project Step By Step

For project-level UI work, do not jump from design source to file edits. First build a project map and implementation sequence.

Record:

- **Existing project structure:** routes/screens, components, state, services, assets, styles/tokens, tests, build scripts.
- **Current ownership boundaries:** which files own presentation, state, providers, platform adapters, and composition.
- **Target module map:** what modules must exist after the change and what each module owns.
- **Dependency direction:** presentation depends on state interfaces, state depends on provider interfaces, providers depend on platform/API details. Dependencies should not point back upward.
- **Implementation slices:** smallest ordered steps that each leave the project buildable and reviewable.
- **Validation after each slice:** test, screenshot, manual check, or contract check proving that slice works.

Use this sequence for larger changes:

1. Inspect the existing project and name the current architecture.
2. Identify the target visual/behavioral source of truth.
3. Draft the module map and dependency direction.
4. Define thin vertical slices, with acceptance checks for each slice.
5. Implement one slice at a time.
6. Verify and update the spec before moving to the next slice.

Do not create a broad refactor just because the project is imperfect. Refactor only the boundaries needed for the confirmed UI work.

### 4. Confirm Scope With The User

Do not start full-scope implementation until the user has confirmed the design direction or explicitly waived confirmation.

Only treat confirmation as waived when the user clearly says to skip the spec/confirmation, for example: "skip the spec, just code it", "不用确认，直接改", or "先别问，直接按这个做".

Confirmation is required for:

- Multi-component layout or cross-component behavior.
- Motion timing/easing, morphs, route transitions, or gesture behavior.
- Interaction states that affect user flow, such as validation, loading, destructive actions, or modal dismissal.
- Medium/low quality sources where important values are inferred.

Confirmation can be skipped for fast-path changes that are single-property visual edits with explicit source values.

Ask for confirmation using a short message that names the source, target, and the 3 most important values:

> I will use `design-source.html` as the design source and align `TargetModule` to: layout `...`, tokens `...`, motion/state `...`. Confirm and I will start editing.

If the user cannot view live renders, keep confirmation text-based and summarize the visual result instead of asking them to inspect a local screen.

### 5. Implement Against The Spec File

When approved, edit the implementation in layers:

1. Tokens/theme.
2. Shell/layout containers.
3. Core repeated components.
4. State-specific components.
5. Motion and interaction.

Prefer existing framework patterns and local component boundaries. Avoid unrelated rewrites. Do not invent a new design language when a prototype already defines one.

At the start of each implementation pass, state the spec file path and the exact spec sections or drift items being implemented. If a requested change is outside the current spec, update the spec or ask for confirmation before coding.

For modular or service-backed UI work, add module-interface and service/provider passes around the original layer order without replacing it. Keep modules independently testable while implementing:

- Presentation modules must not import concrete service clients directly.
- Service/provider modules must not know visual layout details.
- State modules should accept injected services, clocks, storage, or platform adapters when those dependencies affect behavior.
- Prefer small adapters at platform edges instead of scattering native calls through UI components.

### 6. Verify Incrementally

Run project tests and capture screenshots. A clean compile is not evidence of visual correctness.

Verify by layer when the change is large:

1. After tokens/theme.
2. After shell/layout.
3. After repeated components.
4. After states.
5. After motion/interaction.

For modular or service-backed UI work, also verify module interfaces, state tests, and service/provider contract tests at the slice where those modules are introduced.

Screenshot guidance:

- **Web:** prefer existing project screenshot or visual regression scripts. Otherwise use the `webapp-testing` skill for Playwright-driven screenshots.
- **Native/mobile/desktop:** use framework preview, simulator/emulator, device screenshot tooling, or desktop screenshot tooling. If no direct screenshot path exists, report the limitation and verify what can be verified.
- **Module testability:** run or add targeted tests for state and service/provider modules when behavior changes. Visual screenshot checks do not replace unit/contract tests for services.

Compare like a diff, not a glance: put target and implementation at the same size side by side or overlaid, then check region by region. If possible, use screenshot diff / pixel diff tools in addition to visual inspection.

Walk `references/visual-fidelity-checklist.md`.

Append verification evidence to the spec file: test commands, screenshot paths, viewport/state coverage, pixel-diff results when available, and remaining gaps.

### 6a. Work In No-Live-Preview Channels

When the user is in a channel where they cannot view local renders, such as WeChat:

- Send short progress notes before long tool runs.
- Do not ask the user to "look at the browser" unless they can actually access it.
- Report verification as text: screenshot path, viewport, states captured, major matching areas, and remaining visual gaps.
- If screenshots are useful, save or attach them when the channel supports media; otherwise describe the diff by region.
- Use text confirmation such as "confirm", "continue", or "adjust X" for decisions.

For visual summaries, prefer this shape:

```text
Source: design.html, quality high
Target: desktop island shell
Matched: width/radius/background/motion
Still different: toolbar spacing + icon size
Next fix: layout layer
```

### 7. Fix Visual Drift In A Loop

If screenshots show drift, do not make broad taste changes. Produce a prioritized diff list where each item names:

- Element or region.
- Property that differs.
- Target value or source evidence.
- Actual behavior.
- Layer responsible: token, layout, component, state, motion, or content.

Fix one layer at a time in this order:

1. **Token:** color, font, spacing scale, radius, shadow, border, opacity, blur.
2. **Layout:** viewport, grid/flex, positioning, alignment, responsive constraints.
3. **Component:** hierarchy, repeated item dimensions, internal spacing, icons, content rules.
4. **State:** hover, active, focus, loading, empty, error, disabled, selected.
5. **Motion:** timing, easing, transform origin, keyframes, reduced motion.

After each layer, screenshot or otherwise verify again. If the same region drifts after 3 loops, stop broad edits and request a better source or a narrower decision from the user.

When in runnable-HTML → component fidelity mode (`references/html-to-component-fidelity.md`), the prioritized diff list is mandatory and must be emitted as that reference's self-diff report (Dropped Ledger, Merge Ledger, Environment Risks) before claiming fidelity. A silent drop or merge is a dishonest fidelity claim. The ghost-overlay check in that reference is the strongest tool for surfacing sub-pixel deltas.

Append each drift loop to the spec file before the next fix pass. The next pass must implement from that updated drift list, not from memory of the screenshot.

## Templates And References

- Use `templates/design-spec-template.md` for full specs.
- Use `references/visual-fidelity-checklist.md` after implementation or during polish.
- Use `references/product-liveness.md` when the source is static or thin and the result must feel like a shipped product — it supplies the 12-dimension kit (states, micro-interactions, real content density, scroll design, depth, business atmosphere, detail polish, edge cases, adaptation, performance, token system, motion-library selection), the easing tokens, a 15-point self-check, and a ready-made product-grade prompt.
- Use platform references when translating a source into Flutter, SwiftUI, Android Compose, Qt/QML, or desktop overlay code.
  - `references/cross-platform-ui-fidelity.md`
  - `references/mobile-native-fidelity.md`
  - `references/qml-desktop-fidelity.md`

## Anti-Patterns

Avoid these failure modes:

- Starting work without a confirmed source, or silently picking one when several candidates exist.
- Starting implementation immediately from a screenshot without extracting tokens and states.
- Summarizing a few headline components instead of enumerating every element, so element heights and the spacing between elements are never measured and get filled with model defaults.
- Recording per-element sizes but never recording the gaps and padding *between* elements, where most visible drift actually lives.
- Copying the same height or spacing value element by element instead of tokenizing it, so "uniform" rows and gaps drift by a pixel each.
- Asking the model to "make it look like this" repeatedly without a written diff.
- Treating the design spec as a chat response instead of a file-backed development contract.
- Continuing implementation from memory after a spec file exists.
- Changing code for a requirement that is absent from the spec without updating the spec first.
- Editing files before mapping the existing project structure and deciding the next implementation slice.
- Trying to build the final UI in one pass instead of moving through testable slices.
- Building a visually accurate UI whose components directly call concrete services and cannot be tested in isolation.
- Mixing presentation, state, and provider logic in one file because the source design is a single screen.
- Treating an inspiration reference as a pixel-accurate target without asking.
- Mixing unrelated redesign ideas into a fidelity task.
- Changing layout, colors, and motion all at once without being able to isolate drift.
- Treating a successful compile as proof of visual correctness.
- Using giant screenshots as the only context when source CSS/HTML/Figma values are available.
- Ignoring interaction states and motion until the end.
- Treating a static frame as if it specified "one default state, no motion, happy path only", then shipping exactly that instead of proposing a labeled product-grade liveness layer.
- Building only the default state — no loading/skeleton, empty, error+retry, pressed, selected, or disabled states — so the page reads as a screenshot.
- Gating standard states and micro-interactions (tap-back, stagger entrance, skeleton loading) behind a blocking question, then stalling even though the user said to build it directly.
- Reinventing a thin ad-hoc set of animations/states each time instead of applying the `references/product-liveness.md` kit, or reflexively picking one animation library without naming the stack's alternatives.
- Shipping `linear` easing, Lorem ipsum, gray placeholder boxes, flat single-shadow surfaces, one font size, or uniform spacing, then wondering why a faithful build "looks static".
- Skipping dark mode, safe-area, or `prefers-reduced-motion` fallbacks.
- Inventing business modules (coupons, countdown, live, ranking) or real data the user never specified instead of confirming them first.
- Using the fast path for motion, multi-state, or multi-component changes.
- Asking the user to inspect a live preview in a chat where they cannot see it.
- In HTML-fidelity mode: snapping exact source values to framework scale buckets (`184px` → `w-48`), flattening source DOM nesting, or substituting framework default fonts/animations for source values.
- Claiming pixel fidelity without emitting the self-diff report, or hiding a dropped property / merged wrapper instead of listing it.

## Useful Prompts

### Extract Design Spec

```text
Analyze the attached prototype/source as a design source. Do not write implementation code yet. Extract a precise design spec covering source quality, layout, tokens, existing implementation status, components, states, motion, interaction logic, content rules, risk register, and acceptance checks. Mark inferred values clearly.
```

### Compare Current Screenshot To Prototype

```text
Compare the current implementation screenshot against the target prototype. Produce a prioritized visual diff list with exact issues: spacing, size, alignment, color, typography, shadows, radius, overflow, state, and motion. Classify each issue by token/layout/component/state/motion/content. Do not suggest broad redesigns.
```

### Implement From Confirmed Spec

```text
Implement only the confirmed design spec. Preserve existing architecture and data flow. Change tokens and components in layers. After each major layer, run the relevant tests and capture screenshots for the required states.
```

## Output Expectations

For small changes, the spec can be a concise section in the chat. For larger or reusable UI work, save it in the project under a docs/specs/plans location consistent with the repository.
When section 3c applies and the repository has no stronger convention, use `docs/design-specs/` or `.agent/design-specs/` as the default file-backed contract path.

After implementation, report:

- Source used and source quality.
- Files changed.
- Verification run.
- Screenshot states captured.
- Remaining visual gaps or risks.
