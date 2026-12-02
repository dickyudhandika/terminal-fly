# Fix: Clipboard paste, top-edge content clipping, corner radius

## Goal
Fix three UI issues in Terminal Fly: (1) Cmd+V paste doesn't work, (2) terminal content is clipped at the top under the transparent title bar, (3) window corner radius is too rounded — set to 8px.

## Current context / assumptions
- Project: `~/Documents/terminal-fly/` — Swift macOS app, commit `30bd9cd`
- Build: `bash scripts/build.sh release` → binary at `build/release/TerminalFly`
- Tests: `build/release/TerminalFly --test` (192 logic checks), `--uitest` (51 window checks, 1 pre-existing flaky failure on "on-screen window")
- Verify: `bash scripts/verify.sh release`
- **No Xcode on this machine** — `swiftc` direct compile via `scripts/build.sh`

### Root causes

**Issue 1 — Cmd+V paste doesn't work:**
The app uses `.accessory` activation policy (no Dock icon, no main menu bar). Without a main menu, macOS never routes Cmd+V through the responder chain. SwiftTerm's `MacTerminalView` has a `paste(_:)` method (`@objc open func paste`) that reads `NSPasteboard.general` and sends text to the shell — but it's only reachable via the Edit menu's "Paste" command, which doesn't exist in an accessory app.

**Issue 2 — Top-edge content clipped:**
`PanelController.swift` line 36 uses `.fullSizeContentView` + line 76 `titlebarAppearsTransparent = true`. This makes `panel.contentView` span the entire window including the title bar area. The terminal view is pinned to `contentView.topAnchor` (line 124), which is the **top of the window** — under the transparent title bar where the traffic light buttons (close/min/zoom) live. The first 1-2 lines of terminal output are hidden behind those buttons.

**Issue 3 — Corner radius too rounded:**
No explicit `cornerRadius` is set anywhere. macOS default for `.titled` + `.utilityWindow` windows is ~10px. User wants 8px.

### Key files
- `Sources/TerminalFly/Window/PanelDelegate.swift` — `TerminalFlyPanel` (NSPanel subclass)
- `Sources/TerminalFly/Window/PanelController.swift` — panel creation, content view install
- `Sources/TerminalFly/Terminal/TerminalView.swift` — `TerminalSurface` (SwiftTerm subclass)
- `Sources/TerminalFly/Herdr/HerdrDisplaySurface.swift` — herdr terminal view
- `Sources/TerminalFly/Testing/UITests.swift` — window-server UI tests

## Architecture / proposed approach
1. **Paste**: Override `performKeyEquivalent(with:)` on `TerminalFlyPanel` to intercept Cmd+V and call `paste(nil)` on the first responder. This bypasses the missing main menu and routes the keystroke directly to SwiftTerm's existing paste method.
2. **Top clipping**: Pin the terminal view to `panel.contentView!.safeAreaLayoutGuide.topAnchor` instead of `contentView.topAnchor`. The safe area guide excludes the title bar region, so terminal content starts below the traffic lights.
3. **Corner radius**: Set `panel.contentView?.layer?.cornerRadius = 8` with `masksToBounds = true` in `PanelController.init`.

## Step-by-step tasks

### Step 1: Override `performKeyEquivalent` for Cmd+V paste
**File:** `Sources/TerminalFly/Window/PanelDelegate.swift`

Add to the `TerminalFlyPanel` class (after `canBecomeMain`, before the closing `}`):

```swift
/// Routes Cmd+V to the terminal view's `paste(_:)` method.
///
/// The app is a menu-bar accessory (`.accessory` activation policy) so there
/// is no main menu bar and no Edit menu. Without one, macOS never sends
/// `paste(_:)` through the responder chain even though SwiftTerm implements
/// it. This override bridges the gap: intercept Cmd+V at the panel level and
/// forward it to the first responder, which is the terminal view.
override func performKeyEquivalent(with event: NSEvent) -> Bool {
    let modifiers = event.modifierFlags.intersection(.deviceIndependentFlagsMask)
    guard modifiers == .command, event.charactersIgnoringModifiers == "v" else {
        return super.performKeyEquivalent(with: event)
    }
    // Walk the responder chain — the first responder is the terminal view.
    if let responder = firstResponder,
       responder.responds(to: #selector(NSStandardKeyBindingMethod.paste(_:))) {
        responder.try(to: #selector(NSStandardKeyBindingMethod.paste(_:)), with: event)
        return true
    }
    return super.performKeyEquivalent(with: event)
}
```

Note: `try(to:with:)` is the AppKit method that sends an action up the responder chain. If `firstResponder` is the `TerminalSurface` (which inherits SwiftTerm's `paste(_:)`), this calls it directly.

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
# Expected: ==> built .../build/TerminalFly.app
```

### Step 2: Fix top-edge content clipping — pin to safe area
**File:** `Sources/TerminalFly/Window/PanelController.swift`

In the `install(_ view: NSView)` method (line 115), replace the four constraints:

**Current code (lines 121-126):**
```swift
NSLayoutConstraint.activate([
    view.leadingAnchor.constraint(equalTo: contentView.leadingAnchor),
    view.trailingAnchor.constraint(equalTo: contentView.trailingAnchor),
    view.topAnchor.constraint(equalTo: contentView.topAnchor),
    view.bottomAnchor.constraint(equalTo: contentView.bottomAnchor),
])
```

**Replace with:**
```swift
// Pin to the safe area so terminal content starts below the transparent
// title bar (traffic light buttons). Without this, the first 1-2 lines
// are hidden behind the title bar area.
let guide = contentView.safeAreaLayoutGuide
NSLayoutConstraint.activate([
    view.leadingAnchor.constraint(equalTo: guide.leadingAnchor),
    view.trailingAnchor.constraint(equalTo: guide.trailingAnchor),
    view.topAnchor.constraint(equalTo: guide.topAnchor),
    view.bottomAnchor.constraint(equalTo: guide.bottomAnchor),
])
```

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
# Expected: ==> built .../build/TerminalFly.app
build/release/TerminalFly --uitest 2>&1 | tail -3
# Expected: same pass/fail counts as before (no regression)
```

### Step 3: Set corner radius to 8px
**File:** `Sources/TerminalFly/Window/PanelController.swift`

After line 77 (`panel.isOpaque = false`), add:

```swift
// 8px corner radius — less rounded than the macOS default (~10px).
panel.contentView?.wantsLayer = true
panel.contentView?.layer?.cornerRadius = 8
panel.contentView?.layer?.masksToBounds = true
```

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
# Expected: ==> built .../build/TerminalFly.app
```

### Step 4: Add UI test for paste key equivalent
**File:** `Sources/TerminalFly/Testing/UITests.swift`

Add a new test group (find an existing group boundary near line 350, before the final `return`):

```swift
TestHarness.group("Panel — Cmd+V routes to paste") {
    let controller = PanelController()
    let panel = controller.panel as TerminalFlyPanel

    // Synthesize a Cmd+V event and feed it to performKeyEquivalent.
    let event = NSEvent.keyEventWithType(
        .keyDown,
        location: .zero,
        modifierFlags: .command,
        timestamp: 0,
        windowNumber: panel.windowNumber,
        context: nil,
        characters: "v",
        charactersIgnoringModifiers: "v",
        isARepeat: false,
        keyCode: 9  // KeyV
    )

    // performKeyEquivalent returns true if handled. It should return true
    // because the panel overrides it for Cmd+V, and the first responder
    // (the terminal surface) responds to paste(_:).
    // Note: we can't easily assert the paste content reached the shell
    // without a full integration test, but the key equivalent being
    // handled is the necessary precondition.
    if let event {
        let handled = panel.performKeyEquivalent(with: event)
        TestHarness.expect(handled, "Cmd+V is handled by the panel")
    } else {
        TestHarness.expect(false, "could not create NSEvent for Cmd+V")
    }
}
```

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
build/release/TerminalFly --uitest 2>&1 | grep -E "Cmd.*V|paste|PASS|FAIL" | head -5
# Expected: "ok   Cmd+V is handled by the panel" or visible pass
```

### Step 5: Add UI test for top-edge content visibility
**File:** `Sources/TerminalFly/Testing/UITests.swift`

Add after the paste test:

```swift
TestHarness.group("Panel — content starts below title bar") {
    let controller = PanelController()
    controller.show()
    RunLoop.current.run(until: Date().addingTimeInterval(0.3))

    let panel = controller.panel
    guard let contentView = panel.contentView else {
        TestHarness.expect(false, "panel has a content view")
        return
    }

    // The safe area top inset should be > 0 (title bar height ~28px).
    // If the terminal view is pinned to safeAreaLayoutGuide.topAnchor,
    // its top edge must be below the content view's top edge by at
    // least the title bar height.
    let safeTop = contentView.safeAreaLayoutGuide.layoutFrame.minY
    let contentTop = contentView.bounds.minY
    TestHarness.expect(safeTop > contentTop,
                       "safe area top is below content top (title bar excluded)")

    controller.hide()
}
```

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
build/release/TerminalFly --uitest 2>&1 | grep -E "title bar|content starts|PASS|FAIL" | head -5
# Expected: "ok   safe area top is below content top (title bar excluded)"
```

### Step 6: Add UI test for corner radius
**File:** `Sources/TerminalFly/Testing/UITests.swift`

Add after the title bar test:

```swift
TestHarness.group("Panel — corner radius is 8px") {
    let controller = PanelController()
    guard let layer = controller.panel.contentView?.layer else {
        TestHarness.expect(false, "panel content view has a layer")
        return
    }
    TestHarness.equal(layer.cornerRadius, 8, "corner radius is exactly 8px")
}
```

**Verification:**
```bash
cd ~/Documents/terminal-fly && bash scripts/build.sh release 2>&1 | tail -3
build/release/TerminalFly --uitest 2>&1 | grep -E "corner|radius|PASS|FAIL" | head -5
# Expected: "ok   corner radius is exactly 8px"
```

### Step 7: Run full verify suite
```bash
cd ~/Documents/terminal-fly && bash scripts/verify.sh release 2>&1 | tail -5
# Expected: ALL CHECKS PASSED (minus the pre-existing flaky "on-screen window" uitest)
```

### Step 8: Commit
```bash
cd ~/Documents/terminal-fly && git add -A && git commit -m "Fix paste, top-edge clipping, and corner radius

- Cmd+V paste: override performKeyEquivalent on TerminalFlyPanel to
  route Cmd+V to the first responder's paste(_:) method. The accessory
  app has no main menu, so the responder chain never received Cmd+V.
- Top-edge clipping: pin terminal view to safeAreaLayoutGuide instead
  of contentView.topAnchor. With fullSizeContentView + transparent
  title bar, content was hidden behind the traffic light buttons.
- Corner radius: set contentView.layer.cornerRadius to 8px (was macOS
  default ~10px).
- Added UI tests for all three fixes."
```

## Tests / validation

| Step | Command | Expected output |
|------|---------|-----------------|
| 1-3 | `bash scripts/build.sh release 2>&1 \| tail -3` | `==> built .../TerminalFly.app` |
| 4 | `build/release/TerminalFly --uitest 2>&1 \| grep "Cmd.*V"` | `ok   Cmd+V is handled by the panel` |
| 5 | `build/release/TerminalFly --uitest 2>&1 \| grep "title bar"` | `ok   safe area top is below content top` |
| 6 | `build/release/TerminalFly --uitest 2>&1 \| grep "corner"` | `ok   corner radius is exactly 8px` |
| 7 | `bash scripts/verify.sh release 2>&1 \| tail -5` | `ALL CHECKS PASSED` (or only pre-existing flaky failure) |

Manual verification after implementation:
1. Launch Terminal Fly, copy text from any app, click terminal, press Cmd+V → text appears in shell
2. Position panel at top-left corner → first line of terminal output visible below the traffic lights
3. Visual: window corners are 8px (subtle, not too rounded)

## Risks, tradeoffs, and open questions

1. **`performKeyEquivalent` scope** — The override intercepts ALL Cmd+V events while the panel is key. This is correct for a terminal (Cmd+V always means "paste"), but if we ever add other views that handle paste differently, the override would need to check the first responder type.

2. **Safe area on non-fullSizeContentView** — If we later remove `.fullSizeContentView` from the style mask, the safe area top inset becomes 0 and this change is a no-op (content already starts below the title bar). Safe either way.

3. **`cornerRadius` + `masksToBounds` on contentView** — This clips the terminal view to rounded corners. SwiftTerm renders its own background, so if SwiftTerm's background doesn't match the panel's, there could be a visual gap at the corners. Verify visually that the terminal background fills the rounded area.

4. **`try(to:with:)` availability** — This is a standard AppKit method on `NSResponder` since macOS 10.0. No availability concern.

5. **Cmd+C (copy) not handled** — This plan only fixes paste (Cmd+V). Copy (Cmd+C) has the same problem (no main menu → no responder chain). If the user wants copy too, add `event.charactersIgnoringModifiers == "c"` to the same override and forward to `copy(_:)`. Left out of this plan because the user only asked for paste.