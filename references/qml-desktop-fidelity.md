# Qt/QML And Desktop Overlay Fidelity

Use for Qt/QML, Deepin/DDE widgets, Electron/Tauri shells, WPF, Avalonia, or desktop overlay UI.

## Extract

- Window type, layer, focus behavior, click-through behavior, always-on-top/desktop-level rules.
- Screen edges, taskbar/dock avoidance, multi-monitor behavior, and scaling.
- QML anchors/layouts, implicit sizes, fixed sizes, and resize constraints.
- Blur, opacity, shadow, radius, color, and animation values.
- Keyboard shortcuts, global hotkeys, outside-click dismissal, and escape behavior.

## Architecture

Separate:

- Shell/window module: window flags, layer, position, focus, display routing.
- Presentation module: QML/visual components.
- State module: state machine for idle/listening/thinking/speaking/error or equivalent.
- Provider module: audio, sensors, APIs, local files, model/session bridge, or native platform calls.

The shell should not own provider logic. Presentation should not call concrete services directly.

## Verification

- Screenshot the overlay in each state on the target desktop.
- Test state machines with fake time and fake providers.
- Test service/provider modules without rendering the window.
- Manually verify focus stealing, window stacking, multi-monitor placement, and restart behavior.

## Common Drift

- Desktop scaling changes fixed pixel values.
- The overlay steals focus or blocks clicks unexpectedly.
- Effects differ between X11 and Wayland.
- Window chrome, compositor blur, or taskbar avoidance changes the intended frame.
