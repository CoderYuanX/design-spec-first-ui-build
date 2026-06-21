# Visual Fidelity Checklist

Use after implementation or during a polish pass.

## Layout

- Overall proportions match the source.
- Containers align to the same edges or centerlines.
- Spacing follows the source scale.
- Fixed-format elements have stable dimensions.
- Responsive constraints prevent overlap.
- Layout remains stable when content changes.

## Visual Tokens

- Background, surface, and accent colors match or are intentionally mapped.
- Text colors preserve hierarchy and contrast.
- Radius, borders, opacity, blur, and shadows match source intent.
- Gradients use the same direction, stops, and intensity.
- Existing tokens were preserved where they already matched the source.

## Typography

- Font family and fallback are appropriate.
- Sizes, weights, and line heights match hierarchy.
- Text does not overflow buttons, chips, rows, or panels.
- Long content truncates or wraps intentionally.
- Letter spacing and line height do not distort compact UI.

## Components And States

- Every source component has an implementation counterpart.
- Parent/child component hierarchy matches the source layout.
- Empty/loading/error/success/disabled/hover/active/selected states are handled.
- Collapsed/expanded or modal/overlay states render when relevant.
- Repeated rows/cards use consistent dimensions and spacing.
- Icons and controls use familiar symbols where possible.

## Motion And Interaction

- Trigger and start/end states are documented.
- Animation duration and easing match source intent.
- Morphs preserve anchor and transform origin.
- Hover/press/focus states are visible and not jumpy.
- Keyboard focus order is logical.
- Outside-click, escape, dismissal, and navigation behavior match the spec.
- Reduced-motion behavior is implemented when feasible.

## Accessibility

- Text/background contrast is sufficient for normal reading.
- Focus indicators are visible.
- Color is not the only signal for critical state.
- Touch/click targets are large enough for the target platform.
- Motion does not block use when reduced motion is preferred.

## Verification

- Required tests pass.
- Screenshots are captured for key states.
- Screenshots use the same viewport/scale as the target when possible.
- Pixel/screenshot diff is used when available.
- Visual drift is listed by token/layout/component/state/motion/content.
- The final report names remaining visual gaps instead of hiding them.
- If the user cannot view a live preview, the report includes screenshot paths, viewport, states captured, and a text diff by region.
