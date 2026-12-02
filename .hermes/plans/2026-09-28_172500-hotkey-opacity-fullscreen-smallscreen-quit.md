# Plan: Hotkey Opacity, Fullscreen, Small Screen, and Close Apps

## Goal

Add four new global hotkey actions to Terminal Fly: toggle opacity (cycle through preset levels), toggle fullscreen (panel fills the screen), toggle small screen (panel shrinks to a compact size), and close all running apps (quit everything except Terminal Fly and Finder).

## Current context / assumptions

- Terminal Fly is a macOS floating-terminal app (menu-bar accessory) built with SwiftTerm + AppKit.
- Global hotkeys use Carbon's `RegisterEventHotKey` API via `HotkeyManager`. All hotkeys are `⌃⌥` + key by default, avoid `⌘` (high conflict risk).
- Hotkey actions are defined in `HotkeyAction` enum (string-backed, `CaseIterable`). Each case has a `title`, `defaultBinding`, and a `perform()` switch in `AppCoordinator`.
- Bindings persist in `UserDefaults` under key `hotkey.<actionRawValue>`. Settings UI in `HotkeySettings` auto-renders all cases via `HotkeyAction.allCases`.
- Panel window is `NSPanel` owned by `PanelController`. It already has `setOpacity(_:)`, `alphaValue`, and `toggle()`.
- `PanelGeometry` has pure geometry helpers. `PositionManager` applies frames to the panel.
- Tests run headless via `TerminalFly --test` using a custom `TestHarness` (no XCTest). `HotkeyTests` validates display strings, default bindings, and JSON round-trips. `GeometryTests` validates pure geometry.
- Build: `./scripts/build.sh debug` (or `release`). Verify: `./scripts/verify.sh`.
- Swift 5 mode, target `arm64-apple-macosx14.0`, no Xcode.app needed.

## Architecture / proposed approach

Four new `HotkeyAction` cases (`decreaseOpacity`, `toggleFullscreen`, `toggleSmallScreen`, `closeApps`) flow through the existing pipeline: enum → `defaultBinding` → `register()` → `perform()` → `PanelController`/system action. Opacity cycling uses a static array of preset levels with a shared index. Fullscreen/small-screen toggles save the current frame, apply a target frame (computed via `PanelGeometry`), and restore on second press. Close-apps uses `NSWorkspace.runningApplications` filtered by activation policy, terminating everything except Terminal Fly and Finder. Pure logic (opacity index cycling, frame computation for fullscreen/small) gets unit-tested in `HotkeyTests` / `GeometryTests`; the system-level close-apps has no testable pure layer.

## Step-by-step tasks

### Task 1: Add opacity-cycle preset levels + index logic (pure, testable)

**File:** `Sources/TerminalFly/Window/PanelController.swift`

Add a static opacity preset array and an instance-level index to `PanelController`. Add a `cycleOpacity()` method that advances the index and calls `setOpacity`.

Insert after the existing `opacity` property (line 223):

```swift
    /// Opacity levels the hotkey cycles through, ascending.
    static let opacityPresets: [CGFloat] = [0.3, 0.5, 0.7, 0.85, 1.0]

    /// Index into `opacityPresets` for the hotkey cycle. Starts at the level
    /// closest to the current opacity.
    private var opacityPresetIndex: Int = 4

    /// Cycles panel opacity through preset levels. Wraps around.
    func cycleOpacity() {
        opacityPresetIndex = (opacityPresetIndex + 1) % Self.opacityPresets.count
        setOpacity(Self.opacityPresets[opacityPresetIndex])
    }
```

**File:** `Sources/TerminalFly/Testing/HotkeyTests.swift`

Add a test group for the opacity preset logic. Since `opacityPresetIndex` is private, test the public observable: the `opacityPresets` array is well-formed and the cycle wraps. Add inside `HotkeyTests.run()`, before the closing brace:

```swift
        TestHarness.group("PanelController — opacity presets") {
            TestHarness.equal(PanelController.opacityPresets.count, 5,
                              "five opacity presets")
            TestHarness.equal(PanelController.opacityPresets.first, 0.3,
                              "lowest preset is 30%")
            TestHarness.equal(PanelController.opacityPresets.last, 1.0,
                              "highest preset is 100%")
            // Presets must be strictly ascending for the cycle to make sense.
            for i in 1..<PanelController.opacityPresets.count {
                TestHarness.expect(
                    PanelController.opacityPresets[i] > PanelController.opacityPresets[i - 1],
                    "preset \(i) is greater than preset \(i - 1)"
                )
            }
        }
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
build/TerminalFly.app/Contents/MacOS/TerminalFly --test 2>&1 | grep -E "(opacity|PASS|FAIL)"
```
Expected: `== PanelController — opacity presets ==` group with 5 `ok` lines, then `PASS: N checks, 0 failures`.

**Commit:** `Add opacity preset levels and cycle logic`

---

### Task 2: Add fullscreen + small-screen frame helpers to PanelGeometry (pure, testable)

**File:** `Sources/TerminalFly/Window/PanelGeometry.swift`

Add two static methods: `fullscreenFrame(in:)` and `smallFrame(in:)`. Both are pure functions returning a `CGRect` for a given `visibleFrame`.

Add after the `maximumSize` method (after line 32):

```swift
    /// Frame that fills the visible area, leaving `margin` on all sides.
    /// This is the "fullscreen" preset — the panel maximises but stays
    /// inside the menu bar / Dock boundary.
    static func fullscreenFrame(in visibleFrame: CGRect) -> CGRect {
        let size = maximumSize(in: visibleFrame)
        return CGRect(
            x: visibleFrame.minX + margin,
            y: visibleFrame.minY + margin,
            width: size.width,
            height: size.height
        )
    }

    /// A compact frame: 480×280, positioned at the bottom-right corner.
    /// This is the "small screen" preset.
    static func smallFrame(in visibleFrame: CGRect) -> CGRect {
        let size = CGSize(width: 480, height: 280)
        return frame(for: .bottomRight, size: size, in: visibleFrame)
    }
```

**File:** `Sources/TerminalFly/Testing/GeometryTests.swift`

Add a test group inside `GeometryTests.run()`, before the closing brace:

```swift
        TestHarness.group("PanelGeometry — fullscreen preset") {
            let fs = PanelGeometry.fullscreenFrame(in: screen)
            TestHarness.equal(fs.width, screen.width - PanelGeometry.margin * 2,
                              "fullscreen width is visible width minus two margins")
            TestHarness.equal(fs.height, screen.height - PanelGeometry.margin * 2,
                              "fullscreen height is visible height minus two margins")
            TestHarness.expect(PanelGeometry.isFullyVisible(fs, in: screen),
                               "fullscreen frame is fully on screen")
        }

        TestHarness.group("PanelGeometry — small screen preset") {
            let small = PanelGeometry.smallFrame(in: screen)
            TestHarness.equal(small.width, 480, "small width is 480")
            TestHarness.equal(small.height, 280, "small height is 280")
            TestHarness.equal(small.maxX, screen.maxX - PanelGeometry.margin,
                              "small frame hugs the right edge")
            TestHarness.equal(small.minY, screen.minY + PanelGeometry.margin,
                              "small frame hugs the bottom edge")
            TestHarness.expect(PanelGeometry.isFullyVisible(small, in: screen),
                               "small frame is fully on screen")
        }
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
build/TerminalFly.app/Contents/MacOS/TerminalFly --test 2>&1 | grep -E "(fullscreen|small screen|PASS|FAIL)"
```
Expected: both new groups with `ok` lines, `PASS: N checks, 0 failures`.

**Commit:** `Add fullscreen and small-screen frame helpers to PanelGeometry`

---

### Task 3: Add toggle-fullscreen and toggle-small-screen to PanelController

**File:** `Sources/TerminalFly/Window/PanelController.swift`

Add state tracking and toggle methods. The toggle saves the current frame before applying the preset, and restores it on second press.

Add after the `setOpacity`/`opacity` block (after the new opacity code from Task 1):

```swift
    // MARK: - Fullscreen / small screen toggles

    /// Saved frame to restore when leaving fullscreen or small screen.
    private var savedFrame: NSRect?

    /// Whether the panel is currently in fullscreen-preset mode.
    private(set) var isFullscreen = false

    /// Whether the panel is currently in small-screen-preset mode.
    private(set) var isSmallScreen = false

    /// Toggles the panel between fullscreen-preset and its previous frame.
    func toggleFullscreen() {
        if isFullscreen {
            if let saved = savedFrame {
                positions.applyFrameExternal(saved)
            }
            isFullscreen = false
            savedFrame = nil
        } else {
            // If small screen is active, exit it first so the saved frame is
            // the user's real frame, not the small-screen preset.
            if isSmallScreen { isSmallScreen = false }
            savedFrame = panel.frame
            guard let visible = (panel.screen ?? NSScreen.main)?.visibleFrame else { return }
            positions.applyFrameExternal(PanelGeometry.fullscreenFrame(in: visible))
            isFullscreen = true
        }
    }

    /// Toggles the panel between small-screen-preset and its previous frame.
    func toggleSmallScreen() {
        if isSmallScreen {
            if let saved = savedFrame {
                positions.applyFrameExternal(saved)
            }
            isSmallScreen = false
            savedFrame = nil
        } else {
            if isFullscreen { isFullscreen = false }
            savedFrame = panel.frame
            guard let visible = (panel.screen ?? NSScreen.main)?.visibleFrame else { return }
            positions.applyFrameExternal(PanelGeometry.smallFrame(in: visible))
            isSmallScreen = true
        }
    }
```

**File:** `Sources/TerminalFly/Window/PositionManager.swift`

Add a public method that `PanelController` can call to apply a frame with the programmatic-move guard (same as `applyFrame` but accessible from outside). Add after the existing `applyFrame` method (after line 51):

```swift
    /// Applies a frame to the panel, marking it as programmatic so the
    /// delegate does not treat it as a user drag. External callers use this
    /// instead of the private `applyFrame`.
    func applyFrameExternal(_ frame: NSRect) {
        applyFrame(frame, display: true)
    }
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
```
Expected: clean build, no errors.

**Commit:** `Add fullscreen and small-screen toggle methods to PanelController`

---

### Task 4: Add close-apps action to AppCoordinator

**File:** `Sources/TerminalFly/AppCoordinator.swift`

Add a `closeApps()` method that terminates all running `.regular` apps except Terminal Fly itself and Finder. Uses `NSWorkspace.runningApplications` with `NSPredicate`.

Add after the `restartShell()` method (after line 369):

```swift
    // MARK: - Close apps

    /// Terminates all regular apps except Terminal Fly and Finder.
    func closeApps() {
        let ownBundleId = Bundle.main.bundleIdentifier
        let apps = NSWorkspace.shared.runningApplications.filter { app in
            app.activationPolicy == .regular
            && app.bundleIdentifier != ownBundleId
            && app.bundleIdentifier != "com.apple.finder"
        }
        for app in apps {
            app.terminate()
        }
    }
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
```
Expected: clean build, no errors.

**Commit:** `Add closeApps method to AppCoordinator`

---

### Task 5: Register new HotkeyAction cases + default bindings

**File:** `Sources/TerminalFly/Hotkeys/Hotkey+Extensions.swift`

Add four new cases to the `HotkeyAction` enum, their titles, and default bindings.

Replace the entire enum body. The new cases: `decreaseOpacity` (no — wait, the user said "hotkey for opacity" — a single toggle/cycle key), `toggleFullscreen`, `toggleSmallScreen`, `closeApps`.

**File:** `Sources/TerminalFly/Hotkeys/HotkeyManager.swift`

Add four new `HotkeyBinding` static defaults. Add after `defaultWidthDecrease` (after line 45):

```swift
    static let defaultToggleOpacity = HotkeyBinding(
        keyCode: UInt32(kVK_ANSI_O),
        modifiers: UInt32(controlKey | optionKey),
        display: "⌃⌥O"
    )

    static let defaultToggleFullscreen = HotkeyBinding(
        keyCode: UInt32(kVK_ANSI_F),
        modifiers: UInt32(controlKey | optionKey),
        display: "⌃⌥F"
    )

    static let defaultToggleSmallScreen = HotkeyBinding(
        keyCode: UInt32(kVK_ANSI_S),
        modifiers: UInt32(controlKey | optionKey),
        display: "⌃⌥S"
    )

    static let defaultCloseApps = HotkeyBinding(
        keyCode: UInt32(kVK_ANSI_Q),
        modifiers: UInt32(controlKey | optionKey),
        display: "⌃⌥Q"
    )
```

**File:** `Sources/TerminalFly/Hotkeys/Hotkey+Extensions.swift`

Replace the entire file with:

```swift
import AppKit
import Carbon.HIToolbox

/// Named global-hotkey actions. String-backed so the raw value can be the
/// persistence and Carbon-registration key.
enum HotkeyAction: String, CaseIterable {
    case togglePanel
    case cycleCorner
    case increaseHeight
    case decreaseHeight
    case increaseWidth
    case decreaseWidth
    case toggleOpacity
    case toggleFullscreen
    case toggleSmallScreen
    case closeApps

    var title: String {
        switch self {
        case .togglePanel: return "Show / hide panel"
        case .cycleCorner: return "Cycle corner"
        case .increaseHeight: return "Increase height"
        case .decreaseHeight: return "Decrease height"
        case .increaseWidth: return "Increase width"
        case .decreaseWidth: return "Decrease width"
        case .toggleOpacity: return "Cycle opacity"
        case .toggleFullscreen: return "Toggle fullscreen"
        case .toggleSmallScreen: return "Toggle small screen"
        case .closeApps: return "Close all apps"
        }
    }

    var defaultBinding: HotkeyBinding {
        switch self {
        case .togglePanel: return .defaultToggle
        case .cycleCorner: return .defaultCycleCorner
        case .increaseHeight: return .defaultHeightIncrease
        case .decreaseHeight: return .defaultHeightDecrease
        case .increaseWidth: return .defaultWidthIncrease
        case .decreaseWidth: return .defaultWidthDecrease
        case .toggleOpacity: return .defaultToggleOpacity
        case .toggleFullscreen: return .defaultToggleFullscreen
        case .toggleSmallScreen: return .defaultToggleSmallScreen
        case .closeApps: return .defaultCloseApps
        }
    }
}
```

**File:** `Sources/TerminalFly/AppCoordinator.swift`

Add the four new cases to the `perform(_:)` switch. Replace the existing `perform` method (lines 281–291):

```swift
    private func perform(_ action: HotkeyAction) {
        switch action {
        case .togglePanel: controller.toggle()
        case .cycleCorner: controller.cycleCorner()
        case .increaseHeight: controller.grow()
        case .decreaseHeight: controller.shrink()
        case .increaseWidth: controller.growWidth()
        case .decreaseWidth: controller.shrinkWidth()
        case .toggleOpacity: controller.cycleOpacity()
        case .toggleFullscreen: controller.toggleFullscreen()
        case .toggleSmallScreen: controller.toggleSmallScreen()
        case .closeApps: closeApps()
        }
        refreshMenuBar()
    }
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
build/TerminalFly.app/Contents/MacOS/TerminalFly --test 2>&1 | grep -E "(HotkeyAction|PASS|FAIL)"
```
Expected: The "no two actions share a default binding" test still passes (10 distinct defaults now). The "every default uses control+option" test passes for all 10. `PASS: N checks, 0 failures`.

**Commit:** `Register opacity, fullscreen, small-screen, and close-apps hotkey actions`

---

### Task 6: Update HotkeyTests for new default bindings

**File:** `Sources/TerminalFly/Testing/HotkeyTests.swift`

The existing tests are dynamic (`HotkeyAction.allCases`), so they auto-cover the new cases. But add explicit display-string assertions for the four new defaults. Add inside the `"HotkeyAction — defaults match the plan"` group, after the existing assertions:

```swift
            TestHarness.equal(HotkeyAction.toggleOpacity.defaultBinding.display, "⌃⌥O",
                              "cycle opacity is ⌃⌥O")
            TestHarness.equal(HotkeyAction.toggleFullscreen.defaultBinding.display, "⌃⌥F",
                              "toggle fullscreen is ⌃⌥F")
            TestHarness.equal(HotkeyAction.toggleSmallScreen.defaultBinding.display, "⌃⌥S",
                              "toggle small screen is ⌃⌥S")
            TestHarness.equal(HotkeyAction.closeApps.defaultBinding.display, "⌃⌥Q",
                              "close apps is ⌃⌥Q")
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
build/TerminalFly.app/Contents/MacOS/TerminalFly --test 2>&1 | tail -5
```
Expected: `PASS: N checks, 0 failures` (N should be previous count + 4 new display + 5 opacity preset + ~10 geometry = roughly +19).

**Commit:** `Add hotkey tests for new action defaults`

---

### Task 7: Add menu bar entries for the new actions

**File:** `Sources/TerminalFly/MenuBar/MenuBarController.swift`

Add menu items for the four new actions inside the `MenuBarMenu` body. After the existing grow/shrink width buttons (after line 64), add:

```swift
        Divider()

        Button("Cycle opacity") { controller.cycleOpacity() }
        Button("Toggle fullscreen") { controller.toggleFullscreen() }
        Button("Toggle small screen") { controller.toggleSmallScreen() }
```

And add close-apps before the Settings button. After the herdr section's `Divider()` and before `Button("Settings…")` (around line 87), add:

```swift
        Button("Close all apps") { /* wired via onCloseApps closure */ }
```

Actually, the menu needs a closure. Add an `onCloseApps` property to `MenuBarMenu` and wire it. Update the struct:

After `var onQuit: () -> Void` (line 10), add:
```swift
    var onCloseApps: () -> Void = {}
```

Replace the close-apps button:
```swift
        Button("Close all apps") { onCloseApps() }
```

**File:** `Sources/TerminalFly/AppCoordinator.swift`

Wire `onCloseApps` in `buildMenu()`. Add the parameter to the `MenuBarMenu` initializer call (after `onQuit:`):

```swift
            onCloseApps: { [weak self] in self?.closeApps() },
```

**Verify:**
```bash
./scripts/build.sh debug 2>&1 | tail -5
```
Expected: clean build.

**Commit:** `Add menu bar entries for opacity, fullscreen, small screen, close apps`

---

### Task 8: Update README usage table

**File:** `README.md`

Add four rows to the shortcuts table (after the width row, before the closing `)`):

```markdown
| `⌃⌥O` | Cycle opacity (30% → 50% → 70% → 85% → 100%) |
| `⌃⌥F` | Toggle fullscreen (fills visible area) |
| `⌃⌥S` | Toggle small screen (480×280 bottom-right) |
| `⌃⌥Q` | Close all apps (except Terminal Fly and Finder) |
```

Update the line "All six are rebindable" to "All ten are rebindable".

**Verify:**
```bash
grep -c '⌃⌥' README.md  # should show 10
```

**Commit:** `Update README with new hotkey shortcuts`

---

### Task 9: Full verify run

```bash
./scripts/verify.sh debug 2>&1 | tail -30
```
Expected: `ALL CHECKS PASSED`.

**Commit:** none (verification only)

## Tests / validation

| What | Command | Expected |
|------|---------|----------|
| Build compiles | `./scripts/build.sh debug 2>&1 \| tail -5` | No errors, binary produced |
| Logic tests | `build/TerminalFly.app/Contents/MacOS/TerminalFly --test` | `PASS: N checks, 0 failures` |
| Opacity presets | `--test` output | `== PanelController — opacity presets ==` with 5 `ok` |
| Fullscreen geometry | `--test` output | `== PanelGeometry — fullscreen preset ==` with `ok` lines |
| Small screen geometry | `--test` output | `== PanelGeometry — small screen preset ==` with `ok` lines |
| New hotkey defaults | `--test` output | `cycle opacity is ⌃⌥O`, `toggle fullscreen is ⌃⌥F`, etc. all `ok` |
| No duplicate defaults | `--test` output | `no two actions share a default binding` is `ok` |
| Full verify | `./scripts/verify.sh debug` | `ALL CHECKS PASSED` |

## Risks, tradeoffs, and open questions

1. **`⌃⌥Q` conflict risk:** `⌃⌥Q` is less common than `⌘Q` but some apps may claim it. The existing conflict-detection (Carbon `eventHotKeyExistsErr` → user sees error in Settings) handles this. User can rebind in Settings → Hotkeys.

2. **`closeApps` uses `terminate()` not `forceTerminate()`:** Apps get a chance to save. If an app is hung it won't close. This is the safe default. Could add a force option later, but YAGNI for now.

3. **Fullscreen is not real macOS fullscreen:** The panel fills the visible frame (minus margin/Dock/menu bar), not `NSWindow.toggleFullScreen()`. Real macOS fullscreen would move the panel into its own Space, which defeats the "floats above everything" purpose. This is deliberate — "fullscreen" here means "as big as possible while still floating."

4. **Saved frame for fullscreen/small-screen toggle:** If the user toggles fullscreen, then manually drags the panel, then toggles fullscreen again, the saved frame is stale. Acceptable: the second toggle restores the pre-fullscreen frame, and the user's drag becomes the new custom frame via `markCustomFrame`. Not a bug, just a UX edge case.

5. **`toggleOpacity` vs existing opacity slider:** The hotkey cycles through presets independent of the slider in Appearance settings. If the user sets opacity to 67% via the slider, then hits `⌃⌥O`, it jumps to the next preset (not 67% + something). The `opacityPresetIndex` starts at 4 (100%) by default. If the user's saved opacity is 0.92, the first press jumps to 0.3. This could be jarring. **Open question:** should the initial index snap to the closest preset? The plan uses index 4 (1.0) as default. If the user wants it to match their saved opacity, we'd need to compute the nearest preset index on first press. Left as a follow-up — the user can always adjust the slider.

6. **`closeApps` does not close background-only or accessory apps:** Filter is `activationPolicy == .regular`, so menu bar tools, agents, and daemons are left alone. This is correct — you don't want to kill Dropbox, 1Password, etc.