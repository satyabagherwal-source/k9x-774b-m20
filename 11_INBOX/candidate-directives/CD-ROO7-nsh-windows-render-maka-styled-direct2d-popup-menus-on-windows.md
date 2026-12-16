# Candidate Directive: [CD-ROO7] nsh-windows): render Maka-styled Direct2D popup menus on Windows

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T04:28:44.660Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T04:28:44.660Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `third-party/nsh/crates/nsh-platform-windows/src/chrome.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a222c8a2`: nsh-windows): render Maka-styled Direct2D popup menus on Windows. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `third-party/nsh/crates/nsh-platform-windows/src/chrome.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
//! - **Menus**: the application menu is the Win32 menu bar (`SetMenu`) of the
//!   surface's own window and of every normal window of the app's own, each
//!   with a menu of its own, not shown while the window's title bar is hidden
//!   or it is in full screen; the roles of an item act on the window it was
//!   chosen in (its bar, its context menu, a shortcut pressed in it). In-app
//!   context and edit menus are rendered by [`crate::popup_menu`] using
//!   Direct2D/DirectWrite with rounded corners, compact rows, optional icons,
//!   and scrollable overflow, falling back automatically to Win32
//!   `TrackPopupMenuEx` (`HMENU`) for tray menus, when High Contrast or a
//!   screen reader is active, or if Direct2D creation/painting fails. Native
//!   bars and fallback menus are themed dark with the app (uxtheme's
//!   `SetPreferredAppMode` for menus, `WM_UAHDRAWMENU*` for the bar). Their
//!   shortcuts are matched here before the keys reach the app; the editing
//!   roles act on the focused text field by sending it their keys. A popup for
//!   a selectable view's context-menu request sends Copy and Select All to that
//!   view's selection instead.
    /// Generation cou
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
//! - **Menus** are Win32 menus: the application menu is the menu bar
//!   (`SetMenu`) of the surface's own window and of every normal window of
//!   the app's own, each with a menu of its own, not shown while the
//!   window's title bar is hidden or it is in full screen; the roles of an
//!   item act on the window it was chosen in (its bar, its context menu, a
//!   shortcut pressed in it). Bars and context menus (`TrackPopupMenuEx`)
//!   are themed dark with the app (uxtheme's `SetPreferredAppMode` for the
//!   menus, the `WM_UAHDRAWMENU*` messages for the bar, which has no dark
//!   theme of its own). Their shortcuts are matched here before the keys
//!   reach the app; the editing roles act on the focused text field by
//!   sending it their keys. A popup for a selectable view's context-menu
//!   request sends Copy and Select All to that view's selection instead.
    // SAFETY: ends the menu this thread tracks.
    // SAFETY: ends the menu this thread tracks.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T04:28:44.832Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797395324832",
    "title": "nsh-windows): render Maka-styled Direct2D popup menus on Windows",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c0ec383e21b8402d1e1601788e751d9c63382ca7f7fde4bfa35202be174edd29"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-16T04:28:44.833Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "f9d1aa33ffc97a9ce085109301ee33da2d5e466547ee43d6ceccf38c38634ebe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
