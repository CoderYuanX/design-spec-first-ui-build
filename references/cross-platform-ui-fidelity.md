# Cross-Platform UI Fidelity

Use when a visual source must be reproduced on a different platform than the source, such as Figma to iOS/Android, web to desktop, or HTML to QML.

## Translation Rule

Preserve visual intent and measured values, but express them through the target platform's native primitives.

- Keep source measurements explicit unless the target platform requires density-independent units.
- Name every platform translation in the spec: source value, target primitive, and reason.
- Do not use a platform default when the source defines a specific value.
- Do not copy web-only assumptions into native stacks without translating layout, focus, accessibility, and density.

## Platform Mapping

| Source concept | Web | iOS | Android | Flutter | Qt/QML/Desktop |
|---|---|---|---|---|---|
| Component | DOM/component | View/SwiftUI View | View/Composable | Widget | Item/Control |
| State holder | store/hook | Observable/State | ViewModel/state | ChangeNotifier/Riverpod/BLoC | QObject/model |
| Service | API/client | protocol service | repository/client | repository/service | QObject/C++ service |
| Layout | CSS grid/flex | stack/layout | Constraint/Compose layout | Row/Column/Stack | anchors/layouts |
| Snapshot | Playwright | Simulator screenshot | Emulator screenshot | golden/screenshot | window screenshot |

## Spec Requirements

Record:

- Target density/unit assumptions.
- Platform typography mapping.
- Safe-area, status bar, navigation bar, taskbar, or window chrome effects.
- Accessibility model: keyboard, screen reader, focus, reduced motion.
- Input model: mouse, touch, keyboard, remote, stylus, or controller.
- Screenshot verification path.

## Avoid

- Assuming web hover states exist on touch platforms.
- Treating px, pt, dp, and logical pixels as interchangeable without noting density.
- Letting native default fonts/radius/animations override a high-fidelity source.
- Hiding platform constraints instead of recording them as accepted drift.
