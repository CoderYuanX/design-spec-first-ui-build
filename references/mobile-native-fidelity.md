# Mobile Native Fidelity

Use for SwiftUI/UIKit, Jetpack Compose/Android Views, React Native, or Flutter when reproducing a visual source.

## Extract

- Frame size, safe-area behavior, density, and orientation.
- Type scale, font family, weight, line height, and dynamic type behavior.
- Touch targets and gesture alternatives.
- Navigation bars, bottom bars, sheets, dialogs, keyboard overlap, and system chrome.
- Loading, empty, error, disabled, selected, focused, pressed, and scrolled states.

## Architecture

Separate:

- View/presentation: renders props/state only.
- State/view model: owns UI state transitions and validation.
- Provider/service: owns network, storage, sensors, permissions, media, or native bridge calls.
- Composition: wires real providers to view models and views.

Every provider should have a fake for tests. Every state module should be testable without launching a simulator.

## Verification

- Capture simulator/emulator screenshots for each required viewport and state.
- Run state/view-model unit tests for behavior.
- Run provider contract tests with fakes or a mocked transport.
- Use golden/snapshot tests when the stack supports them.

## Common Drift

- Text changes size because dynamic type or font scaling was ignored.
- Content hides behind safe areas, gesture bars, or the software keyboard.
- Press/focus states are missing because the source only showed default state.
- Web spacing was copied without translating px to target logical units.
