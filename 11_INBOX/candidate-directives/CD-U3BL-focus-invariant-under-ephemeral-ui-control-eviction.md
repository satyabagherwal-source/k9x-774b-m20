# Candidate Directive: [CD-U3BL] Focus Invariant Under Ephemeral UI Control Eviction

<!-- PROVENANCE_START
{
  "source_repository": "shayanabbas1-dbdelve-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:01:33.945Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shayanabbas1-dbdelve-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shayanabbas1-dbdelve-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:01:33.945Z`  
> **Learning ID**: `LEARN-EVO-shayanabbas1-dbdelve-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When an interactive or focus-bearing element is destroyed, hidden, or evicted from an immediate/retained UI tree, the runtime MUST NOT allow the focus handle to become orphaned or dangling. The UI controller MUST explicitly verify if the control being removed owns the active window focus, and if so, systematically redirect focus to the nearest ancestor container or stable workspace root BEFORE the element node is unmounted.

**WHY**: In modern desktop frameworks (GPUI, Cocoa, WinUI, Slint), action dispatch routing is hierarchical and originates from the currently focused node up through its ancestor responder chain. If an element holding focus is unmounted without transferring focus, the responder chain breaks. Subsequent global shortcuts or mouse clicks on sibling dispatchers (e.g., an "Add Filter" button relying on workspace-level action handling) fail silently because the event router cannot locate an active responder path from the nonexistent focus target.

**WHEN TO APPLY**:
- Any tree-based UI framework (Rust GPUI, React, Flutter, Swift AppKit) where action dispatch traverses the focus tree.
- Dynamic list editing: removing filter rows, closing editor tabs, deleting active spreadsheet cells, dismissing modal dialogs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified GPUI pattern from src/workspace/filters.rs
pub(crate) fn remove_filter(
    &mut self,
    action: &RemoveFilter,
    window: &mut Window,
    cx: &mut Context<Self>,
) {
    let Some(Tab::Object(id)) = self.profile().map(|p| p.session.active) else {
        return;
    };
    let row = action.row;
    match self.filter_rows_mut(id) {
        Some(filters) if row < filters.len() => {
            // Check if the exact control being removed currently owns the window focus
            let is_focused = filters[row]
                .value
                .focus_handle(cx)
                .is_focused(window);

            // Evict the row from storage
            let removed = filters.remove(row);

            // If the evicted control owned focus, restore focus to a stable ancestor
            if is_focused {
                self.refocus_front();
            }
        }
        _ => return,
    }
}

// Bulk eviction invariant: std::mem::take followed by any-match check
pub(crate) fn clear_filter(
    &mut self,
    _: &ClearFilter,
    window: &mut Window,
    cx: &mut Context<Self>,
) {
    let Some(Tab::Object(id)) = self.profile().map(|p| p.session.active) else {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:01:34.160Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670894160",
    "title": "Focus Invariant Under Ephemeral UI Control Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "shayanabbas1-dbdelve-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9e2866e1f93fb7069680e5de08ba50761c52bd5e3fe1bc32b4b4b01562580740"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-19T09:01:34.160Z"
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
  "auth_token": "5b83e777c0b7b754779907ea7a7ed988400dbffcb6aaa14a051ae0717d66565d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
