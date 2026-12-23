# Candidate Directive: [CD-ZNPA] Transcript-Visible Index Decoupling for Safe Agent Reversal

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "a3071040",
  "license": "MIT",
  "timestamp": "2026-12-23T08:16:35.518Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `a3071040`).  
> **License**: MIT | **Timestamp**: `2026-12-23T08:16:35.518Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    // CORRUPTS TRANSCRIPT: ui_index 2 might be an internal ToolResult block in message 0!
    messages.truncate(ui_index);
}
```

**VERIFICATION METHOD**:
Create a test transcript containing interleaved tool messages and verify that rewinding to visible turn $K$ preserves all storage messages required by visible turn $K$ while discarding downstream messages.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:16:35.518Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013795518",
    "title": "Transcript-Visible Index Decoupling for Safe Agent Reversal",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "b9ef721cb001b461fe4d4a70042c311358c3f2d4068063a7c29d51221e657bec"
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
        "Harvested/verified timestamp recorded: 2026-12-23T08:16:35.518Z"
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
  "auth_token": "0db71a8a692b1c2cc76389a3fe8c970c33aef5e04d8c53901b93e01deee99f38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
