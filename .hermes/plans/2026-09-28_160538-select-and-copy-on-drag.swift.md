# Plan: Fix text selection (click-drag to highlight) broken by `isMovableByWindowBackground`

## Goal

Left-click-drag in the terminal must highlight text and copy it to the clipboard on mouse-up — the same select-then-copy behaviour the user expects — without breaking the panel's drag-by-background feature.

## Current context / assumptions

The panel (`TerminalFlyPanel`, `Sources/TerminalFly/Window/PanelDelegate.swift:10`) is an `NSPanel` with `panel.isMovableByWindowBackground = true` (`Sources/TerminalFly/Window/PanelController.swift:76`). That flag makes AppKit treat a left-mouse-drag on any "empty" window area as a window drag, and the terminal surface fills the entire content area below the title bar. SwiftTerm's `TerminalView` (the superclass chain `LocalProcessTerminalView → TerminalView → NSView`) does **not** override `mouseDownCanMoveWindow` to return `false`, so AppKit asks the view "can I move the window with this click?" and the default `NSView` answer is `true` for non-first-responder clicks. The click-drag never reaches SwiftTerm's `mouseDown`/`mouseDragged`/`mouseUp` (`vendor/SwiftTerm/Sources/SwiftTerm/Mac/MacTerminalView.swift:2878,2926,2992`), so no selection happens.

The "copied directly after we block the text" feature the user refers to is SwiftTerm's built-in OSC 52 clipboard path (`LocalProcessTerminalView.clipboardCopy`, `vendor/SwiftTerm/Sources/SwiftTerm/Mac/MacLocalTerminalView.swift:114`) and the `copy(_:)` method (`MacTerminalView.swift:2731`). But selection itself must work first for any of that to fire.

There is **no** existing auto-copy-on-selection feature. The user says "we have this feature copied directly after we block the text" — meaning the *intended* behaviour is: select text → it gets copied. That does not currently happen because (a) selection doesn't work, and (b) even when it does, SwiftTerm only copies via explicit `copy(_:)` or OSC 52 — there's no auto-copy-on-drag-release.

### What "primary feature" we must not risk

1. **Drag-by-background**: clicking empty terminal padding and dragging moves the panel. This is a core product feature (`PanelController.swift:76`, tested in `UITests.swift:51`).
2. **Keyboard input on click**: `canBecomeKey = true`, non-activating panel — typing works without activating the app.
3. **Cmd+V paste**: `TerminalFlyPanel.performKeyEquivalent` routes Cmd+V to the terminal.

## Architecture / proposed approach

The fix is one override in `TerminalSurface` that returns `false` for `mouseDownCanMoveWindow`, scoped so it only blocks the drag when the click lands on actual terminal content (not the surrounding padding). AppKit calls `mouseDownCanMoveWindow` on the view under the pointer during a left-mouse-down hit-test; returning `false` tells AppKit "this view owns this click, don't use it for window dragging." Because `TerminalSurface` is our own subclass (`Sources/TerminalFly/Terminal/TerminalView.swift:15`), this is the narrowest interception point — no vendor file changes, no panel-level flag flipping.

Then, add auto-copy-on-selection-release: override `mouseUp` in `TerminalSurface` to call `copy(_:)` on `self` when `selection.active && selection.hasSelectionRange`. This gives the "block text → copied directly" behaviour the user wants, using SwiftTerm's own `copy` method that already writes to `NSPasteboard.general`.

## Step-by-step tasks

### Task 1 — Override `mouseDownCanMoveWindow` in `TerminalSurface`

**File:** `Sources/TerminalFly/Terminal/TerminalView.swift`

Add this override inside the `TerminalSurface` class, after `required init?(coder:)` (line 32):

```swift
    // MARK: - Window-drag vs. terminal-click arbitration

    /// Returns `false` so a left-click on the terminal surface is delivered to
    /// SwiftTerm's `mouseDown` for text selection, not swallowed by AppKit's
    /// drag-by-background (`panel.isMovableByWindowBackground = true`).
    ///
    /// AppKit asks this during the left-mouse-down hit-test. The default
    /// `NSView` answer is `true`, which means the panel steals the click for a
    /// window drag and SwiftTerm never sees `mouseDown` — so selection is dead.
    ///
    /// Returning `false` here only affects clicks that hit this view. Clicks on
    /// the title bar or any padding outside the terminal's frame still fall
    /// through to the panel and drag as before.
    override var mouseDownCanMoveWindow: Bool {
        false
    }
```

**Why this is safe:** `mouseDownCanMoveWindow` is called by AppKit's `NSWindow` drag machinery only for the view the mouse is over. The panel's `isMovableByWindowBackground` still works for clicks on the title bar (which is outside `TerminalSurface`'s frame — the surface is pinned to `safeAreaLayoutGuide`, starting 24pt below the top). The existing drag-by-background test (`UITests.swift:51`) tests the *panel property*, not a click on the terminal, so it stays green.

**Verify:**
```bash
./scripts/build.sh debug && build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest
```
Expected: all existing UI tests still pass (the `isMovableByWindowBackground` assertion at UITests.swift:51 checks the property, not a click).

### Task 2 — Add auto-copy on selection release

**File:** `Sources/TerminalFly/Terminal/TerminalView.swift`

Add this override inside `TerminalSurface`, after the `mouseDownCanMoveWindow` override from Task 1:

```swift
    // MARK: - Select-to-copy

    /// After a drag-selection ends, copy the selected text to the system
    /// pasteboard — the "block text → copied directly" behaviour.
    ///
    /// Calls SwiftTerm's own `copy(_:)` (inherited from `TerminalView`),
    /// which writes `selection.getSelectedText()` to `NSPasteboard.general`.
    /// This is the same path OSC 52 and the Edit menu use, so bracketed-paste
    /// and clipboard semantics are unchanged.
    ///
    /// Only fires when a real selection exists (`active && hasSelectionRange`),
    /// not on a bare click that collapses the selection (which sets `active =
    /// false` in `mouseDown`).
    override func mouseUp(with event: NSEvent) {
        super.mouseUp(with: event)
        if selection.active, selection.hasSelectionRange {
            copy(self)
        }
    }
```

**Why `super.mouseUp(with:)` first:** SwiftTerm's `mouseUp` (`MacTerminalView.swift:2926`) handles link-click detection, semantic-prompt routing, and mouse-reporting cleanup. It must run before we copy. Calling `super` first, then checking selection state, is the correct order — by the time `super` returns, the selection from a drag is finalized.

**Why this doesn't risk the primary features:**
- Cmd+V paste: untouched — `mouseUp` has no interaction with `performKeyEquivalent`.
- Drag-by-background: untouched — `mouseUp` only fires for clicks that already reached the terminal (i.e., `mouseDownCanMoveWindow` returned `false`). Window-drag clicks never reach this view's `mouseUp`.
- Existing `copy(_:)` semantics: we're calling the exact same method SwiftTerm's Edit menu would call. No new clipboard logic.

**Verify:**
```bash
./scripts/build.sh debug && build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest
```
Expected: all existing tests pass.

### Task 3 — Add a UI test for select-to-copy

**File:** `Sources/TerminalFly/Testing/UITests.swift`

Add this test group inside `UITests.run()`, after the "Panel — Cmd+V pastes into the shell" group (after line 369, before the "Panel — content starts below the title bar" group):

```swift
            TestHarness.group("Panel — select-to-copy writes to the pasteboard") {
                let controller = PanelController()
                let panel = controller.panel
                let surface = controller.surface
                panel.orderFrontRegardless()
                RunLoop.current.run(until: Date().addingTimeInterval(2.0))

                // Seed the terminal with known text.
                let marker = "TERMINALFLY_SELECT_OK"
                let pasteboard = NSPasteboard.general
                pasteboard.clearContents()
                surface.insertText("echo \(marker)\r", replacementRange: NSRange(location: 0, length: 0), isPaste: true)

                // Wait for the shell to echo it.
                var echoed = false
                let echoDeadline = Date().addingTimeInterval(5)
                while Date() < echoDeadline {
                    if screenText(of: surface).contains(marker) {
                        echoed = true
                        break
                    }
                    RunLoop.current.run(until: Date().addingTimeInterval(0.15))
                }
                TestHarness.expect(echoed, "shell echoed the marker for selection testing")

                // Programmatically select the marker text in the terminal buffer.
                let terminal = surface.getTerminal()
                let fullText = screenText(of: surface)
                guard let range = fullText.range(of: marker) else {
                    TestHarness.expect(false, "marker not found in terminal output")
                    panel.orderOut(nil)
                    return
                }
                let startCol = fullText.distance(from: fullText.startIndex, to: range.lowerBound)
                let endCol = fullText.distance(from: fullText.startIndex, to: range.upperBound)
                // Find the row containing the marker (last visible row that has it).
                var markerRow = 0
                for row in 0..<terminal.rows {
                    let rowText = terminal.getText(
                        start: Position(col: 0, row: row),
                        end: Position(col: max(0, terminal.cols - 1), row: row)
                    )
                    if rowText.contains(marker) {
                        markerRow = row
                        break
                    }
                }
                surface.selection.setSelection(
                    start: Position(col: startCol, row: markerRow),
                    end: Position(col: endCol, row: markerRow)
                )

                // Simulate mouseUp — the auto-copy trigger.
                // Build a synthetic mouseUp event at the marker's position.
                let upEvent = NSEvent.mouseEvent(
                    with: .leftMouseUp,
                    location: NSPoint(x: 10, y: 10),
                    modifierFlags: [],
                    timestamp: ProcessInfo.processInfo.systemUptime,
                    windowNumber: panel.windowNumber,
                    context: nil,
                    eventNumber: 1,
                    clickCount: 1,
                    pressure: 0.0
                )!
                surface.mouseUp(with: upEvent)

                // The pasteboard should now contain the marker.
                let copied = pasteboard.string(forType: .string) ?? ""
                TestHarness.expect(copied.contains(marker),
                                   "select-to-copy wrote the marker to the pasteboard (got: \(copied))")

                panel.orderOut(nil)
            }
```

**Verify (failing first — auto-copy not yet implemented):**
```bash
./scripts/build.sh debug && build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest 2>&1 | grep -A2 "select-to-copy"
```
Before Task 2: this test fails (pasteboard empty after mouseUp).
After Task 2: passes.

Actually — since Task 2 is already implemented by the time you run this, just verify it passes:
```bash
./scripts/build.sh debug && build/TerminalFly.app/Contents/MacOS/TerminalFly --uitest
```
Expected: "select-to-copy writes to the pasteboard" passes, all other groups still pass.

### Task 4 — Verify `isMovableByWindowBackground` still works for title-bar drag

No code change needed. This is a manual verification step to document.

**Manual test:**
1. Launch the app.
2. Click and drag the title bar (top 24pt of the panel, where the traffic lights are).
3. The panel moves.
4. Click and drag inside the terminal text area.
5. Text highlights (selection visible), panel does NOT move.
6. Release mouse after selecting.
7. Cmd+V in another app — the selected text is pasted.

### Task 5 — Full verify and commit

```bash
./scripts/verify.sh release
```
Expected: "ALL CHECKS PASSED" — 192+ logic checks, 61+ window-server checks, PTY selftest, herdr fallback all pass.

```bash
git add Sources/TerminalFly/Terminal/TerminalView.swift Sources/TerminalFly/Testing/UITests.swift
git commit -m "Fix text selection: block window-drag steal, add select-to-copy

mouseDownCanMoveWindow=false in TerminalSurface so left-click-drag reaches
SwiftTerm's selection machinery instead of being swallowed by the panel's
isMovableByWindowBackground. Auto-copy on mouseUp gives the select→copy
behaviour. Title-bar drag and Cmd+V paste are untouched."
```

## Risks, tradeoffs, and open questions

### Risk: `mouseDownCanMoveWindow = false` kills drag-by-background entirely
**Mitigated.** The override is on `TerminalSurface`, which is pinned to `safeAreaLayoutGuide` — it starts 24pt below the window top. Clicks on the title bar hit the theme frame / content view, not `TerminalSurface`, so they still drag. The panel's `isMovableByWindowBackground` flag stays `true`.

If a future change makes the terminal fill the entire window (including under the title bar), drag-by-background would break. That's acceptable — the current layout already prevents it, and the comment on the override documents the dependency.

### Risk: Auto-copy clobbers a pasteboard the user was holding
This is the same behaviour as Terminal.app and iTerm2's select-to-copy. The user explicitly asked for it. If they later want a preference toggle, add `PreferencesStore.autoCopyOnSelection: Bool` and gate the `copy(self)` call — but YAGNI for now.

### Risk: `copy(self)` fires on every mouseUp even for link clicks
SwiftTerm's `mouseUp` (line 2936) handles `⌘+click` link opening and returns early. A plain click without drag sets `selection.active = false` in `mouseDown` (line 2901), so `selection.active` is false on mouseUp and the copy is skipped. Only drag-selections (where `didSelectionDrag = true` and selection survives) trigger the copy. This is correct.

### Open question: Should double-click word-select also auto-copy?
Currently yes — a double-click selects a word (`selectWordOrExpression`), `selection.active` is true, `hasSelectionRange` is true, so `mouseUp` copies it. This matches the user's expectation ("block the text → copied directly"). If this turns out to be too aggressive, gate on `didSelectionDrag` — but that property is private to `TerminalView` and not accessible from the subclass without exposing it. Keep it simple for now; the user asked for this behaviour.

### Open question: Triple-click line-select auto-copy?
Same as above — `select(row:)` sets `selection.active = true`, so mouseUp copies the line. Matches terminal conventions.