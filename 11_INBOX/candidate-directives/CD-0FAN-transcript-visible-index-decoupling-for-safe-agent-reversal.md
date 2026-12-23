# Candidate Directive: [CD-0FAN] Transcript-Visible Index Decoupling for Safe Agent Reversal

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T08:17:11.112Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T08:17:11.112Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent supports conversation rewinding, undo operations, or message manipulation commands (e.g., `/rewind N`), the command arguments **MUST** map strictly to the 1-based index of user-visible display messages rendered in the user interface. The system **MUST NOT** map user input directly to the internal storage or provider message array. All associated provider-side session tokens, prompt-cache trackers, and compaction observations **MUST** be explicitly reset or invalidated prior to truncating the storage vector.

**WHY**:
Agent session transcripts store dozens of synthetic, non-visible entities: tool call cards, tool result frames, system notifications, compaction summaries, and soft-interrupt reminders. If a user runs `/rewind 3` intending to rewind to the 3rd turn visible on their screen, indexing into the underlying storage array will rewind past tool calls belonging to turn 1, deleting valid user history and stranding orphaned tool receipts. Furthermore, failing to purge upstream session IDs allows stale conversation state on the provider side to collide with the truncated history.

**WHEN TO APPLY**:
All interactive agent runtimes featuring session persistence, transcript branches, or undo/rewind facilities.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/agent/conversation_reset.rs
pub struct SessionMessageIndices {
    pub storage_index: usize,
    pub is_user_visible: bool,
}

pub fn resolve_rewind_target(
    stored_messages: &[SessionMessageIndices],
    user_visible_index: usize,
) -> Result<usize, String> {
    if user_visible_index == 0 {
        return Err("Rewind index must be 1-based and positive".into());
    }

    let visible_targets: Vec<usize> = stored_messages
        .iter()
        .enumerate()
        .filter_map(|(idx, m)| if m.is_user_visible { Some(idx) } else { None })
        .collect();

    let visible_count = visible_targets.len();
    if user_visible_index > visible_count {
        return Err(format!(
            "Invalid message number: {}. Valid range: 1-{}",
            user_visible_index, visible_count
        ));
    }

    // Resolves to the exact storage boundary representing the visible target
    let target_storage_index = visible_targets[user_visible_index - 1];
    Ok(target_storage_index + 1)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Directly indexing raw storage messages from UI input
pub fn unsafe_rewind(messages: &mut Vec<StoredMessage>, ui_index: usize) {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:17:11.279Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013831279",
    "title": "Transcript-Visible Index Decoupling for Safe Agent Reversal",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang-jcode-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bb06d518a045a87ea8d2902ef4218779c85c456b74b0371fd8063bcab7553093"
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
        "Harvested/verified timestamp recorded: 2026-12-23T08:17:11.279Z"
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
  "auth_token": "c6661a2e692edcea138d416bee8d9ae0853cbd2340432c401b2b29eb2ac9519e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
