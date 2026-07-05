# <Feature/UI> Design Spec

## Source Of Truth

- Primary source:
- Secondary references:
- Current implementation:
- Spec file path:
- Source quality: high / medium / low
- Extraction method: HTML/CSS / Figma / screenshot / prototype / video
- Target platform(s): Web / Desktop / iOS / Android / Cross-platform / Native
- Target stack:
- Missing source states:
- Inferred values:

## Development Contract

- This spec is the source of truth for implementation: Yes / No
- Code changes must map to:
- Out-of-scope changes:
- Requirements needing confirmation before coding:
- Last reviewed before coding:

## Visual Intent

## Project Analysis

- Existing project structure:
- Current architecture:
- Existing routes/screens:
- Existing components:
- Existing state modules:
- Existing service/provider modules:
- Existing style/token system:
- Existing tests/verification tools:

## Target Module Map

- Modules to add:
- Modules to change:
- Modules to preserve:
- Dependency direction:
- Composition boundary:
- Data flow:
- Risks from current architecture:

## Implementation Slices

### Slice 1

- Goal:
- Files/modules:
- Acceptance check:
- Verification:

### Slice 2

- Goal:
- Files/modules:
- Acceptance check:
- Verification:

## Platform Translation

- Source platform:
- Target platform:
- Platform-native primitives to use:
- Platform-native primitives to avoid:
- Differences from source platform:
- Accessibility expectations:
- Screenshot/preview method:

## Layout

- Viewport / surface:
- Primary containers:
- Alignment:
- Spacing scale:
- Responsive behavior:

## Tokens

### Existing Implementation Status

- Existing tokens match source? Yes / Partial / No
- Preserve:
- Override:
- Skip editing:

### Color

- Background:
- Surface:
- Text primary/secondary/muted:
- Accent:
- Danger/warning/success:
- Borders:

### Typography

- Font families:
- Sizes:
- Weights:
- Line heights:

### Shape And Effects

- Radius:
- Borders:
- Shadows:
- Blur/glass:
- Gradients:

## Components

### Element Inventory

Enumerate every layout-bearing element in document/visual order. Identical repeated items can be inventoried once as a token group — note the repeat count instead of duplicating rows. Mark screenshot-derived values `INFERRED`.

| # | Element / DOM path | Role | W × H (fixed/min/content) | Padding | Margin | BG / border / radius | Font (family/size/weight/lh) | Token group |
|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |

### Spacing Map

Spacing recorded as relationships between elements, not just per-element values.

| Container | Between which children | Mechanism (gap / margin / padding) | Value | Source |
|---|---|---|---|---|
|   |   |   |   |   |

### Consistency / Tokens

- Uniform heights (group → value):
- Repeated dimensions (group → value):
- Spacing scale (steps used):
- Shared text sizes:
- Source inconsistencies (reproduce vs normalize):

### <Component Name>

- Purpose:
- Parent / container:
- Children:
- Size:
- Internal layout:
- States:
- Content rules:

## Architecture And Testability

### Module Boundaries

- Presentation modules:
- State modules:
- Service/provider modules:
- Composition boundary:

### Interfaces

- Component inputs/outputs:
- State API:
- Service/provider contracts:
- Platform adapters:

### Independent Tests

- Presentation tests:
- State tests:
- Service/provider tests:
- Contract/integration tests:
- Fakes/mocks needed:

### Coupling Decisions

- Intentional coupling:
- Coupling to avoid:
- Refactor triggers:

## Motion

- Source:
- Trigger:
- Start/end values:
- Entry/exit:
- Hover/press:
- Morph/resize:
- Easing:
- Duration:
- Delay/stagger:
- Transform origin:
- Reduced motion:

## Liveness (only when source is static/thin — see references/product-liveness.md)

- Source-specified motion/state (reproduced, NOT proposed):
- Stack & animation approach (library + one-line reason):
- States built (baseline): default / loading-skeleton / empty / error+retry / pressed / selected / disabled / other:
- Micro-interactions (baseline): tap-back / stagger entrance / tab slide / modal / toast:
- Scroll behavior (baseline): sticky header / reveal-on-scroll / lazy-load / bottom nav:
- Depth & detail (baseline): layered shadows / radius scale / frosted bars / gradient masks:
- Real content (baseline — NO Lorem/gray boxes): domain-real fields used:
- Adaptation (baseline): responsive / safe-area / dark mode:
- Performance (baseline): skeletons / lazy images / transform-opacity only / virtualization:
- Token system: color / type / spacing / radius / shadow / motion tokens defined:
- Easing/duration tokens:
- Structural — NEEDING CONFIRMATION (add-to-cart target, nav destinations, business modules, real data source, gallery swipe, landscape):
- Reduced-motion + dark-mode fallback:

## Interaction Logic

- Click/tap:
- Hover:
- Keyboard/focus:
- Outside click / dismissal:
- Navigation or commands:
- Loading/error behavior:

## No-Live-Preview Summary

- Channel constraints:
- Screenshot paths or attachments:
- Text summary for user:
- Confirmation needed:

## Visual Drift Risk Register

- Inferred values needing screenshot confirmation:
- Missing states:
- Known fidelity risks:
- Acceptable tolerance:

## Implementation Plan

- Theme/tokens:
- Shell/layout:
- Project/module restructuring:
- Module interfaces/test seams:
- Components:
- Screens/states:
- Services/providers:
- Motion/interaction:
- Verification:

## Implementation Trace

- Spec sections implemented:
- Files changed:
- Requirement-to-code mapping:
- Module-to-file mapping:
- Test seam implemented:
- Deviations from spec:
- Spec updates made during implementation:

## Acceptance Checks

- Tests:
- Independent module tests:
- Screenshots:
- Manual checks:
- Pixel/screenshot diff:

## Verification Evidence

- Commands run:
- Screenshot paths:
- Viewports captured:
- States captured:
- Module tests run:
- Pixel diff results:
- Remaining gaps:

## Visual Drift Log

### Drift Pass 1

- Element or region:
- Source evidence:
- Actual behavior:
- Layer responsible:
- Fix:
- Verification:
