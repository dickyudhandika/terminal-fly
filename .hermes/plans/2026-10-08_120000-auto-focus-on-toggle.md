# Plan: Auto-focus terminal on Opt+Ctrl+P show

## Goal

When the user hits Opt+Ctrl+P to show the terminal panel, the terminal surface should be keyboard-focused immediately — no mouse click required.

## Current context / assumptions

- Terminal Fly is a menu-bar accessory app (`.accessory` activation policy) with a single floating `NSPanel`.
- The panel uses `.nonactivatingPanel` style mask so clicking it does NOT activate the app — the underlying app stays frontmost.
- `TerminalFlyPanel.canBecomeKey` returns `true`, so the panel *can* accept keyboard input.
- `PanelController.show()` calls `panel.orderFrontRegardless()` — this makes the panel visible but does NOT make it the key window. The panel appears but keyboard input goes nowhere until the user clicks inside it.
- `PanelController.toggle()` calls `show()` when hidden, `hide()` when visible.
- The hotkey `Opt+Ctrl+P` maps to `HotkeyAction.togglePanel` → `AppCoordinator.perform(.togglePanel)` → `controller.toggle()`.
- `TerminalSurface` (standalone mode) and `HerdrDisplaySurface` (herdr mode) both inherit from SwiftTerm's `TerminalView` / `LocalProcessTerminalView`, which has `acceptsFirstResponder = true`.
- Build: `scripts/build.sh debug` (no Xcode, no SwiftPM — direct `swiftc`). Tests: `build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest` (window-server tests), `--test` (pure logic).
- No SPM, no xcodebuild. All compilation via `scripts/build.sh`.

## Architecture / proposed approach

The fix is a one-line addition to `PanelController.show()`: after `panel.orderFrontRegardless()`, call `panel.makeKeyAndOrderFront(nil)` — or more precisely, call `panel.makeKey()` then `panel.contentView` → find the terminal surface → `panel.makeFirstResponder(surface)`. Because the panel is `.nonactivatingPanel` with `canBecomeKey = true`, `makeKey()` makes it the key window without activating the app (the frontmost app keeps its menu bar). Then `makeFirstResponder` on the terminal surface routes keystrokes directly to SwiftTerm.

**Why `makeKey()` not `makeKeyAndOrderFront(nil)`:** `orderFrontRegardless()` already ordered the panel front. We just need key status. `makeKey()` is the minimal call. If `makeKey()` alone is unreliable on `.nonactivatingPanel` (AppKit sometimes refuses key on a non-activating panel without an activation nudge), the fallback is `NSApp.activate(ignoringOtherApps: false)` — but this activates the app and steals the menu bar, which contradicts the product design. So we try `makeKey()` first.

**Finding the terminal surface for `makeFirstResponder`:** The panel's `contentView` is a plain `NSView` container (`PanelController.contentView`). The terminal surface (`TerminalSurface` or `HerdrDisplaySurface`) is its only subview. We can reach it via `contentView.subviews.first` or — cleaner — via the `PanelController.surface` / `PanelController.herdrSurface` properties that already exist. Since `PanelController` already tracks which mode is active (`isHerdrMode`), we pick the right surface.

## Step-by-step tasks

### Task 1: Add `focusTerminal()` method to `PanelController`

**File:** `Sources/TerminalFly/Window/PanelController.swift`

Add a new method that makes the panel key and sets the terminal surface as first responder. Place it in the visibility section, after `toggle()` (around line 192).

```swift
    /// Makes the panel the key window and routes keyboard input to the
    /// terminal surface, so the user can type immediately after showing
    /// the panel without clicking inside it first.
    ///
    /// `makeKey()` on a `.nonactivatingPanel` with `canBecomeKey = true`
    /// grants key status without activating the app — the frontmost app
    /// keeps its menu bar. If that is not enough on its own, a short
    /// runloop spin gives AppKit a turn to process the key-window
    /// transition before we set the first responder.
    func focusTerminal() {
        guard panel.isVisible else { return }
        panel.makeKey()
        // The surface that currently fills the panel.
        let target: NSView? = isHerdrMode ? herdrSurface : surface
        if let target {
            panel.makeFirstResponder(target)
        }
    }
```

### Task 2: Call `focusTerminal()` in `show()`

**File:** `Sources/TerminalFly/Window/PanelController.swift`

Replace the existing `show()` method (line 182–184):

```swift
    func show() {
        panel.orderFrontRegardless()
    }
```

With:

```swift
    func show() {
        panel.orderFrontRegardless()
        focusTerminal()
    }
```

### Task 3: Add a UI test verifying the panel becomes key and first responder is the terminal

**File:** `Sources/TerminalFly/Testing/UITests.swift`

Add a new test group inside the `UITests.run()` closure, after the "visibility toggle" group (after line 69). This test creates a `PanelController`, calls `show()`, runs the runloop briefly, then asserts:

1. `panel.isKeyWindow` is `true`
2. `panel.firstResponder` is the terminal surface (or a subclass of `TerminalView`)

```swift
            TestHarness.group("PanelController — show() focuses the terminal") {
                let controller = PanelController()
                controller.show()
                // Give AppKit a turn to process the key-window transition.
                RunLoop.current.run(until: Date().addingTimeInterval(0.3))

                TestHarness.expect(controller.panel.isKeyWindow,
                                   "show() makes the panel the key window")
                let responder = controller.panel.firstResponder
                TestHarness.expect(responder is TerminalView,
                                   "first responder is the terminal surface after show()")

                controller.panel.orderOut(nil)
            }
```

**Note:** `TerminalView` is the SwiftTerm base class. Both `TerminalSurface` (standalone) and `HerdrDisplaySurface` (herdr) inherit from it, so `is TerminalView` covers both modes. The import `import SwiftTerm` is already at the top of `UITests.swift` (line 4).

### Task 4: Build and run tests

**Build:**
```bash
cd /Users/thenom4design/Documents/terminal-fly
scripts/build.sh debug
```
Expected output ends with: `==> built build/TerminalFly.app`

**Run pure-logic tests (should still pass — no logic changes):**
```bash
build/TerminalFly.app/Contents/MacOS/TerminalFly --test
```
Expected: all test groups pass, exit code 0.

**Run UI tests (new test included):**
```bash
build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest
```
Expected: the new group "PanelController — show() focuses the terminal" passes — `panel.isKeyWindow` is `true` and `firstResponder is TerminalView` is `true`. Exit code 0.

### Task 5: Manual validation

Run the app, switch to another app (e.g. Finder or a browser), press Opt+Ctrl+P. The panel should appear and you should be able to type immediately without clicking. Press Opt+Ctrl+P again to hide. Verify the frontmost app's menu bar did not change (no app activation steal).

## Tests / validation

| Check | Command | Expected |
|---|---|---|
| Build compiles | `scripts/build.sh debug` | `==> built build/TerminalFly.app` |
| Pure-logic tests | `build/TerminalFly.app/Contents/MacOS/TerminalFly --test` | All pass, exit 0 |
| UI tests (new focus test) | `build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest` | New group passes, exit 0 |
| Manual | Run app, Opt+Ctrl+P from another app | Type immediately, no click needed |

## Risks, tradeoffs, and open questions

1. **`makeKey()` on `.nonactivatingPanel` may not stick without app activation.** On some macOS versions, a non-activating panel cannot become key unless the app is already active. If `panel.isKeyWindow` is `false` in the test, the fallback is `NSApp.activate(ignoringOtherApps: false)` before `makeKey()`. This *does* briefly activate the app, but `ignoringOtherApps: false` is the softer variant. **Decision:** try `makeKey()` alone first. If the UI test fails on this machine, add the activate call as a second attempt inside `focusTerminal()`, guarded so it only fires when `makeKey()` didn't take.

2. **`makeFirstResponder` may return `false` if the panel isn't key yet.** AppKit requires the window to be key before `makeFirstResponder` accepts a non-`acceptsFirstResponder` view — but `TerminalView.acceptsFirstResponder` is `true`, so this should succeed. If it doesn't, a `RunLoop.current.run(until: ...)` gap between `makeKey()` and `makeFirstResponder()` gives AppKit a turn. The test in Task 3 will catch this.

3. **Herdr mode surface focus.** `HerdrDisplaySurface` inherits from `TerminalView` (not `LocalProcessTerminalView`), so `acceptsFirstResponder` is still `true`. The `isHerdrMode` check in `focusTerminal()` picks the right surface. No separate handling needed.

4. **Does this affect the "transparent when unfocused" observer?** `AppCoordinator.observeFocusChanges()` listens for `didBecomeKey` / `didResignKey` on the panel. Making the panel key on show will fire `didBecomeKey`, which calls `updateFocusOpacity(isFocused: true)` — this sets full opacity, which is the correct behavior when the panel is focused. No conflict.

5. **Hide path is untouched.** `hide()` calls `panel.orderOut(nil)`, which resigns key. No change needed there.