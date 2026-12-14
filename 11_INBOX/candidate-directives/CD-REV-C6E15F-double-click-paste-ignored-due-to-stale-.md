# Candidate Directive: Double-Click Paste Ignored Due to Stale Shortcut Modifier (BUG-CROSSPASTE-01)

- **Directive ID**: `CD-REV-C6E15F`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `crosspaste-crosspaste-desktop`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`
- **Observed At**: 2026-12-14T09:05:34.989Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
UI state machine modifiers MUST NOT rely on delta keyboard events (`KeyDown`/`KeyUp`) across application/window visibility boundaries. When a window becomes active, all modifier states must be reset or read directly from the OS toolkit's bitmask.
```

## Identified Root Cause / Problem
`SidePasteboardContentView` tracked modifier state locally via `var isShiftPressed by remember { mutableStateOf(false) }`, updated strictly through keyboard events dispatched to the list. The activation global hotkey itself contained `Shift` (`Shift+Cmd+Space`). When the user released the hotkey, the window was either not yet focused or the composition of the window content was paused while hidden. As a result, the `KeyUp(Shift)` event was swallowed by the OS/AWT and never delivered to Compose. The stale `isShiftPressed = true` caused `onDoubleTap` to abort fast-pasting and instead treat the gesture as extended range selection.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
