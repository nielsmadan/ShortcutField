# Repository Guidelines

This is the single source of truth for agent instructions in this repository.

## Project Structure & Module Organization

`ShortcutField` is a Swift Package for macOS providing in-app shortcut recording. Library sources live in `Sources/ShortcutField/`; keep public API types small and focused, with related behavior split into extension files such as `DiscreteShortcut+Matching.swift` and `DiscreteShortcut+KeyMapping.swift`. Tests live in `Tests/ShortcutFieldTests/` and mirror the library surface with focused suites like `ShortcutTests.swift` and `ContinuousShortcutTests.swift`. The manual demo app is in `Example/ShortcutFieldExample/`. Architecture and current API are documented in `README.md` and this file.

## Build, Test, and Development Commands

Use `just` for the common workflow:

```bash
just setup    # Resolve dependencies, install hooks, and verify the checkout
just doctor   # Verify tools and hook installation
just check    # Format check, lint, strict build, and tests
just build    # Build the package (swift build, warnings as errors)
just test     # Run tests (swift test)
just lint     # Run SwiftLint (--strict)
just format   # Run SwiftFormat
just build-docs # Build DocC docs, fail on any diagnostic (unresolved links, etc.)
just lint-fix  # Auto-fix SwiftLint violations
just example   # Build & run the example app from Example/
just build-example # Build the example app without launching it
just clean     # Remove build directory
just release          # Propose, check, confirm or override, and publish a version (via curtains)
just release minor    # Propose a minor bump through the same confirmation flow
just release --dry-run # Inspect the release proposal without checks or publication
```

`pre-commit` (via `lefthook`) auto-runs `swiftformat` + `swiftlint --strict` on staged Swift files; `pre-push` runs `just check` and `just build-docs` through `curtains run`, so pushing needs `curtains` on `PATH` and `just release` skips whatever the push already passed.

Run `just lint-fix` before submitting when SwiftLint can auto-correct issues.

## Architecture

ShortcutField splits two concerns into distinct types:

- **`DiscreteShortcut`** — fire-once binding: one or more `DiscreteShortcut.Step`s. Single keystrokes, mouse clicks, gestures, and multi-step sequences all collapse into this type. The matcher fires once per full match. The `Shortcut` umbrella enum (`.discrete` / `.continuous`) wraps it alongside `ContinuousShortcut` for code that handles either flavor.
- **`ContinuousShortcut`** — sensitivity-bearing single-step type for throttled continuous fire (scroll-to-zoom etc.). The `kind: ContinuousShortcut.Kind` nested enum restricts it to continuous gestures (scroll / pinch / rotate) at the type level — discrete kinds are unrepresentable.

**Requirement — Tab is recordable.** `ShortcutRecorderField` must always record bare Tab and Shift-Tab as steps, first step included, like any other key. No change may make Tab move focus, end recording, or otherwise become unrecordable, whatever it fixes (keyboard navigation, accessibility, form behaviour). Work that needs Tab for something else needs a different design.

**Requirement — a click starts recording.** Clicking a recorder must start a recording session that stays open until the user finishes it (idle timeout, a click pressed during the session, Escape, focus leaving). On current macOS the release of the click that focused the field reaches the new event monitor, so that release must never end the session.

Changing which inputs a recorder records, or how a session starts and ends, is a major behaviour change for host apps: it needs the owner's decision first, not a ruling made while fixing something else.

**Source structure:**
- `Shortcut.swift` — `Shortcut` umbrella enum: `.discrete(DiscreteShortcut)` / `.continuous(ContinuousShortcut)`, with a `kind` discriminator and forwarded `displayString`. Codable, Hashable, Sendable.
- `DiscreteShortcut.swift` — Fire-once type: one or more `DiscreteShortcut.Step`s (kind + modifiers). Kind covers `.key`, `.mouseButton`, `.scroll`, `.pinchIn/Out`, `.rotateClockwise/CounterClockwise`, `.smartMagnify`. Codable, Equatable, Hashable, Sendable.
- `DiscreteShortcut+Matching.swift` — `DiscreteShortcut.Step.matches(NSEvent)`, `matches(KeyPress)`, the internal `matches(ShortcutEventShape)` that scroll and gesture matching runs through, and the internal `matches(key:characters:modifiers:phase:layoutCharacter:)` test seam behind `matches(KeyPress)`.
- `DiscreteShortcut+DisplayString.swift` — Human-readable display strings (`⌘K`, `Tab`, `Left Click`, `Scroll Up`, `⌘Pinch In`, …); `displayString` joins steps.
- `DiscreteShortcut+KeyMapping.swift` — Special-key names, `keyToCharacter` (UCKeyTranslate, optionally shifted), `NSEvent.ModifierFlags.symbolicRepresentation`.
- `DiscreteShortcut+Symbol.swift` — SF Symbol name mapping for `DiscreteShortcut.Kind` (gesture/scroll icons; `nil` for keys and mouse buttons).
- `ContinuousShortcut.swift` — Sensitivity-bearing single-step type. Nested `ContinuousShortcut.Kind` exposes only continuous cases (scroll / pinch / rotate). Codable, Equatable, Hashable, Sendable.
- `Syntax/ShortcutASCII.swift` — ASCII text syntax: `Shortcut(ascii:)` parser and `.ascii` serialization; `ExpressibleByStringLiteral`.
- `Matching/ShortcutMatcher.swift` — Public matcher facade; dispatches to `SequenceMatcher` (discrete) or `ContinuousMatcher` (continuous).
- `Matching/SequenceMatcher.swift` — Multi-step discrete sequence matcher with per-step idle timeout.
- `Matching/ContinuousMatcher.swift` — Single continuous-shortcut matcher applying the sensitivity throttle.
- `Matching/ShortcutEventDispatcher.swift` — Shared `NSEvent` local-monitor fan-out used by `.onShortcut`.
- `Matching/ShortcutMatchResult.swift` — Matcher result enum (`.fired`, `.continuousFired`, `.advanced`, `.ignored`).
- `Matching/GestureBurstTracker.swift` — Internal: the phased trackpad bursts (`.mayBegin`/`.began` to `.ended`/`.cancelled`) a matcher or the fire-once recorder has claimed, per event type.
- `Matching/ScrollCoast.swift` — Internal: consumes the scroll momentum after a burst a matcher consumed. Shared by `SequenceMatcher` and `ContinuousMatcher`.
- `Matching/NSEvent+Gesture.swift` — Internal: `NSEvent.Phase.startsGesture` / `endsGesture`, `NSEvent.EventType.isContinuousGesture` and `NSEvent.isMomentumScroll`.
- `Matching/ShortcutEventShape.swift` — Internal: value snapshot of the `NSEvent` fields scroll and gesture matching reads; tests build one directly to feed exact deltas and phases.
- `Matching/TextInputFocus.swift` — Internal: focused-responder check behind the text-input gate; `responderOverride` test seam.
- `Matching/ShortcutTracking.swift` — Public `ShortcutTracking.isActive` flag for in-progress multi-step matches; bumped automatically by `SequenceMatcher`.
- `BaseShortcutRecorderField.swift` — Shared `NSSearchField` base for the two recorder fields (cell class, sizing, key-view eligibility, event-monitor storage, click hit-test, recording-session lifecycle: the field's window, disabling, the clear button and VoiceOver).
- `CenteredSearchFieldCell.swift` — Internal `NSSearchFieldCell` subclass that vertically centers text when the bezel is off; the base field's cell class, and the element VoiceOver reads, so it supplies the shortcut as text.
- `ShortcutRecordingState.swift` — Public `ShortcutRecording.isActive` flag (any recorder field capturing), plus the internal `ActiveShortcutRecorder` protocol and `ShortcutRecordingState` registry that ends a previous recorder's session when another begins.
- `ShortcutRecorderView.swift` — SwiftUI recorder (NSViewRepresentable) for `DiscreteShortcut`.
- `ShortcutRecorderField.swift` — AppKit `NSSearchField` subclass for `DiscreteShortcut`. Multi-step capture with 1-second idle timeout; a bare left-click (no modifiers) anywhere in its window finalizes.
- `ContinuousShortcutRecorderView.swift` — SwiftUI recorder with sensitivity slider for `ContinuousShortcut`.
- `ContinuousShortcutRecorderField.swift` — AppKit recorder for `ContinuousShortcut`.
- `ContinuousShortcutRecorderField+Menu.swift` — chevron menu picker for continuous kinds (scroll / pinch / rotate).
- `ShortcutLabel.swift` — Compact, read-only SwiftUI label for a shortcut (icons + hover tooltips, or verbose text); ideal for a shortcut legend.
- `ShortcutLabelStyle.swift` — `.text` / `.compact` render style enum for display labels.
- `OnShortcutModifier.swift` — `.onShortcut()` dispatcher; fires once for discrete shortcuts, throttled-continuous for continuous. Includes the `.onShortcut(_:scope:perform:)` overload; `.window` compares `event.window` with the host window recorded by a background `NSView`.
- `ShortcutScope.swift` — `.app` / `.window` scope for `.onShortcut(_:scope:perform:)`.
- `SuppressShortcutBeep.swift` — `.suppressShortcutBeep()` view modifier and `ShortcutTracking.installBeepSuppression()` (view-free equivalent); installs a `noResponder(for:)` override gated on `ShortcutTracking.isActive`.
- `ThrottleState.swift` — Internal: shared throttle state for continuous-shortcut firing.
- `GestureAccumulator.swift` — Internal: per-burst threshold detection for pinch / rotate / scroll, shared between both recorder fields.
- `SensitivitySliderRepresentable.swift` — internal slider helper used by `ContinuousShortcutRecorderView`.
- `SensitivityMode.swift` — sensitivity mode + position enums.
- `ShortcutField.docc/` — DocC catalog (`just build-docs`).
- `Example/` — Standalone Xcode project with workbench and gallery tabs for manual testing.

## Coding Style & Naming Conventions

This package targets Swift 6.2 (strict concurrency — all new types must be `Sendable`-safe) and macOS 13+. Follow the existing style: 4-space indentation and a 120-character line width. SwiftFormat wraps code to that width (`--maxwidth 120`); SwiftLint's `line_length` rule is disabled. Use UpperCamelCase for types (`ShortcutRecorderView`), lowerCamelCase for properties and methods (`displayString`), and keep file names aligned with the primary type or extension they contain.

## Comments & Documentation

Write a comment only when a reader of the code cannot recover the information from it. Names and signatures are the documentation; a comment that restates them is noise.

**`///` vs `//`.** Use `///` when the information belongs to callers, `//` when it belongs to whoever edits the body. `///` feeds Xcode Quick Help and autocomplete at *every* access level, so an internal helper with a real precondition, a nil-return rule, or a unit still deserves one — the payoff is the editor, not the docs site. DocC publishes only `public`/`open` symbols, so an internal `///` never renders anywhere.

**The test is the caller, not the access level.** Ask whether someone calling this needs the information at the call site. If yes, `///` it regardless of access level. If no, delete it regardless of how public the symbol is. Things that pass: units and ranges (`|magnification|` vs. degrees vs. scroll units, per-event vs. cumulative), preconditions ("the ` @N` suffix must already be stripped"), nil semantics, framework traps (attributed strings ignore the control's `alignment`), and hazards (`event.phase` throws on key events). Things that fail: any sentence recoverable from the signature.

**Access level is easy to misjudge.** Members of a `public extension` are public by default; members of a `public class` or `struct` are *internal* by default. When it matters, check the built symbol graph under `.build/docc` rather than reading the modifier.

**Duplication.** One authoritative explanation per constraint, nearest the code that depends on it. Repeat it only where each site is independently hazardous. The exception is published DocC pages: those are read in isolation, so a public symbol should carry its own explanation even if a sibling page states the same thing.

**Never comment on what is not there** — no notes about removed code, rejected alternatives, or deliberate absences; that belongs in the commit message. Never invent a rationale you cannot verify: if a constant's origin is unknown, document its observable effect and leave the origin alone. Keep `TODO`/`FIXME` tied to a concrete action plus a blocker or issue reference, and preserve functional directives (`swiftlint:disable`) and legal headers.

When a symbol seems to need a comment to be understandable, first check whether it should exist. An identity function or a misleading name is better deleted or renamed than explained.

## Testing Guidelines

Tests use the Swift Testing framework, not XCTest. Prefer `@Test` and `#expect` and keep one responsibility per test file or suite. Name tests after observable behavior, for example `DiscreteShortcutMatchingTests.swift` or `ShortcutRecorderFieldTests.swift`. Run `just test` locally before opening a PR; add or update tests for every public API or matching/recording behavior change.

Unit tests feed hand-built event sequences, and AppKit's real delivery order can differ from them. After changing recorder or matcher event handling, run `just example` and check with real input before calling the change done: click a recorder and it stays recording; record ⌘K ⌘C; record Tab, Shift-Tab and ⇧⎋ as first steps; Escape cancels and keeps the old shortcut; a bare click elsewhere saves the steps.

## Commit & Pull Request Guidelines

Recent history uses short conventional prefixes — only `feat:`, `fix:`, and `chore:`. Keep commit subjects imperative and scoped, for example `fix: handle tab matching in recorder`. Pull requests should include a clear summary, linked issue or plan when relevant, and screenshots or screen recordings for UI changes in `Example/`. Mention any lint, format, or test commands you ran.

## Agent Notes

Do not overwrite unrelated user changes in the working tree. Prefer minimal, targeted edits and update docs or the example app when public behavior changes.
