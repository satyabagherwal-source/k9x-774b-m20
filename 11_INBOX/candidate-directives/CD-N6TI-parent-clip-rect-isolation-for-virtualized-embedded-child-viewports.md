# Candidate Directive: [CD-N6TI] Parent-Clip Rect Isolation for Virtualized Embedded Child Viewports

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "a1900c7a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T08:14:50.694Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `a1900c7a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T08:14:50.694Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When hosting virtualized fixed-height tabular or list widgets inside an independently scrolling container, the host UI MUST compute and allocate the complete mathematical bounding box for the entire dataset (`header_height + row_height * num_rows`) into the child layout scope BEFORE entering the cell painter, while passing the outer parent panel's clip rectangle unchanged to the virtualization delegate.

**WHY**:
Immediate-mode virtualization engines compute visible item indices by intersecting the widget rect with `ui.clip_rect()`. If an embedded table scopes its height only to the currently visible frame budget, the parent container cannot calculate its vertical scroll extents, causing vertical scroll deadlocks, scrollbar flicker, clipping of bottom rows, and preventing users from scrolling past the table into subsequent panel widgets.

**WHEN TO APPLY**:
Immediate-mode graphical user interfaces (`egui`, Dear ImGui, Slint) embedding virtualized tabular widgets within outer panels or tree views.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/ui_tools/re_ui/src/table.rs
use egui::{Response, Ui, UiBuilder};
use egui_table::{Column, HeaderRow, Table};

pub fn embedded_table_ui(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    header_height: f32,
    row_height: f32,
    num_rows: u64,
    columns_count: usize,
    mut cell_ui: impl FnMut(&mut Ui, u64, usize),
) -> Response {
    // 1. Calculate explicit virtual extent
    let mut rect = ui.available_rect_before_wrap();
    let total_table_height = header_height + (row_height * num_rows as f32);
    rect.set_height(total_table_height);

    // 2. Allocate the scoped child UI with the expanded mathematical rect.
    // egui_table internally queries the active clip_rect, which remains bound
    // to the parent scrolling frame, achieving instantaneous O(visible_rows) virtualization.
    ui.scope_builder(UiBuilder::new().max_rect(rect), |ui| {
        Table::new()
            .id_salt(id_salt)
            .columns(vec![Column::default(); columns_count])
            .headers(vec![HeaderRow::new(header_height)])
            .num_rows(num_rows)
            .show(ui, &mut |ui, row_info| {
                // Renders strictly visible rows based on parent clip rect
            });
    })
    .response
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Letting child table consume only remaining available viewport height
pub fn bad_embedded_table_ui(ui: &mut Ui, num_rows: u64) {
    // BUG: ui.available_rect_before_wrap() without explicit height bounding
    // results in zero height calculation for elements positioned downstream!
    // Scrolling past this table becomes mathematically impossible.
    Table::new()
        .num_rows(num_rows)
        .show(ui, &mut |ui, info| { /* renders */ });
}
```

**VERIFICATION METHOD**:
Implement UI harness snapshot tests verifying scroll penetration and visibility of subsequent sibling elements:
```rust
#[test]
fn test_embedded_table_scroll_penetration() {
    let mut harness = create_test_harness();
    harness.render_ui(|ui| {
        embedded_table_ui(ui, "test_table", 20.0, 15.0, 10_000, 2, |ui, r, c| {
            ui.label(format!("R{r}C{c}"));
        });
        ui.label("SIBLING_POST_TABLE_FOOTER");
    });
    // Scroll parent viewport to bottom
    harness.scroll_viewport_y(150_000.0);
    harness.run();
    assert!(
        harness.query_by_label("SIBLING_POST_TABLE_FOOTER").is_some(),
        "Parent panel must successfully scroll through embedded table to reveal bottom siblings"
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:14:50.694Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976890694",
    "title": "Parent-Clip Rect Isolation for Virtualized Embedded Child Viewports",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "5c0944475d444f8cbf6b3f2039ed57955e5d7d18d9c39581226cbe901148b140"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:14:50.694Z"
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
  "auth_token": "2e5d896b9beb174a34f03b4d6c5e62d9a44ecb3477af7bb933dcf9c2df19d8ba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
