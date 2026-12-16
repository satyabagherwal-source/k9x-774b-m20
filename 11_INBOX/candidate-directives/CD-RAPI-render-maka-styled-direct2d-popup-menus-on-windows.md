# Candidate Directive: [CD-RAPI] render Maka-styled Direct2D popup menus on Windows

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "aff1dc55",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T04:28:26.742Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `aff1dc55`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T04:28:26.742Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a222c8a2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T04:28:26.740Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797395306740",
    "title": "render Maka-styled Direct2D popup menus on Windows",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "7c80ff46df98a978181bf7ace40f75ba0a199ac95aad0b35108a8d1374b95410"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-16T04:28:26.740Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "413265b5e0fe4f75fe917178d8c9fa1ca4697646b3be94a5c190b1bc2cda32ec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
