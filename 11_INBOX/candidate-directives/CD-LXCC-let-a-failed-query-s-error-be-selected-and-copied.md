# Candidate Directive: [CD-LXCC] let a failed query's error be selected and copied

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "bb086f0b",
  "license": "GPL-3.0",
  "timestamp": "2026-12-16T21:12:02.316Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `bb086f0b`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-16T21:12:02.316Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/views.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ShayanAbbas1/dbdelve. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7113d2ad`: grid): let a failed query's error be selected and copied. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/views.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    MouseButton, MouseDownEvent, MouseMoveEvent, ParentElement, RenderOnce, SharedString, Stateful,
            let jump =
                at.map(|at| format!("Go to line {}, column {}", at.line + 1, at.character + 1));
            Some(render_query_error(
                &error.message,
                &position,
                jump,
                disconnected,
                cx,
            ))
/// The pane under a run's selectable text: its messages or its error.
///
/// Copy is `Root`'s, which reads the window's selection, and a focused buffer
/// or grid would take the keystroke for a copy of its own first, so a press
/// hands focus to the window's floor, which has no copy of its own.
///
/// `SelectableText` emits its selection's change without asking for a frame,
/// so the highlight would lag the pointer until something else repainted.
/// Hence a frame on every press (a double click's word) and on every move
/// with the button held (a drag).
fn selectable_text_floor<E: InteractiveElement>(pane: E, cx: &mut Context<Workspace>) -> E {
    pane.on_mouse_down(
        MouseButton::Left,
        cx.listener(|workspace, _: &MouseDownEvent, window, cx| {
            workspac
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    MouseButton, MouseDownEvent, ParentElement, RenderOnce, SharedString, Stateful,
    let code = fonts(cx).editor.clone();
            Some(
                div()
                    .size_full()
                    .p(px(layout::SPACE_LG))
                    .flex()
                    .flex_col()
                    .gap(px(layout::SPACE_MD))
                    .child(
                        div()
                            .font_family(code)
                            .text_color(t.danger)
                            .child(format!("{}{position}", error.message)),
                    )
                    .when_some(at, |pane, at| {
                        pane.child(
                            div().flex().child(
                                button(
                                    "jump-to-error",
                                    format!(
                                        "Go to line {}, column {}",
                                        at.line + 1,
                                        at.character + 1
                                    ),
                                    Tone::Quiet,
                                    Control::Compact,
       
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7113d2ad` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T21:12:02.314Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797455522314",
    "title": "let a failed query's error be selected and copied",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ShayanAbbas1/dbdelve",
    "source_uri": "https://github.com/ShayanAbbas1/dbdelve",
    "source_version": "HEAD",
    "content_hash": "c86d7fb872f8a010db3e5334854e309850ae65690c0c429bbc0441a511ba5ab5"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T21:12:02.314Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "787dd304f467abe04986bac75a6a3f042180874ea35332efd7b66f28eda91f95"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
