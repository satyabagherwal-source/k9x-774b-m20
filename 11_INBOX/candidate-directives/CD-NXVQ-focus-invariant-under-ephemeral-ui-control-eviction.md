# Candidate Directive: [CD-NXVQ] Focus Invariant Under Ephemeral UI Control Eviction

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "ed6b6dee",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:56:47.175Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `ed6b6dee`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:56:47.175Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        return;
    };
    let Some(filters) = self.filter_rows_mut(id) else {
        return;
    };

    // Swap out the vector to iterate over evicted handles
    let evicted_filters = std::mem::take(filters);
    if evicted_filters
        .iter()
        .any(|row| row.value.focus_handle(cx).is_focused(window))
    {
        self.refocus_front();
    }
    self.apply_filter(id, Some(evicted_filters), cx);
    cx.notify();
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly evicting UI elements without inspecting focus ownership
pub(crate) fn remove_filter_unsafe(&mut self, row: usize, cx: &mut Context<Self>) {
    if let Some(filters) = self.active_filters_mut() {
        if row < filters.len() {
            filters.remove(row); // DEAD FOCUS TRAP: If this row had focus, focus is now null.
            cx.notify();         // Window action dispatch completely severed.
        }
    }
}
```

**VERIFICATION METHOD**: Automated UI integration harness asserting bounds and action routability post-deletion:
```rust
#[gpui::test]
fn verify_action_dispatch_after_focused_control_removal(cx: &mut TestAppContext) {
    let (workspace, cx) = launch_test_workspace(cx);
    click_selector(cx, "add-filter");
    click_selector(cx, "filter-value"); // Acquire focus in editor
    cx.simulate_input("id");
    settle(cx);
    click_selector(cx, "remove-filter-0"); // Remove focused row
    assert!(cx.debug_bounds("remove-filter-0").is_none());
    
    // Invariant: Clicking "add-filter" MUST successfully dispatch to the workspace
    click_selector(cx, "add-filter");
    assert!(cx.debug_bounds("remove-filter-0").is_some(), 
        "Action failed: focus was orphaned when previous editor was removed");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:56:47.173Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670607173",
    "title": "Focus Invariant Under Ephemeral UI Control Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ShayanAbbas1/dbdelve",
    "source_uri": "https://github.com/ShayanAbbas1/dbdelve",
    "source_version": "HEAD",
    "content_hash": "4d5163c4d77dabecb74966c73dbc62776586bf68360ab291639bdfcd794f8093"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:56:47.173Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "9924076c81f1d5724c418e82a9c67aacb791acfb2b1cbaf8459804fdf2732c94"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
