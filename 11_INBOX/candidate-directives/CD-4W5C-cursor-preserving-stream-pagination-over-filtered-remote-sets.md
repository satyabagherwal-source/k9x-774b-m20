# Candidate Directive: [CD-4W5C] Cursor-Preserving Stream Pagination Over Filtered Remote Sets

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:46:20.969Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:20.969Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:  
When consuming paginated RPC endpoints where server-side filtering or heterogeneous object wrappers occur (e.g., service messages, action notices, tombstoned records), stream pagination MUST return an explicit pagination cursor or raw boundary tuple `Option<RawTailCursor>` independently of whether any valid business entities were extracted from the batch. A batch yielding zero extracted domain objects MUST NOT be interpreted as end-of-stream (EOF).

**WHY**:  
Telegram channels frequently contain consecutive service messages (e.g., pin notices, user joins, photo updates). If a client queries 100 messages and all 100 are filtered out as service messages, treating an empty domain vector as EOF prematurely aborts the scan, truncating historical exports or skipping valid media messages that follow.

**WHEN TO APPLY**:  
In all cursor-based API integrations (Telegram MTProto, Slack conversations, Discord history, Twitter/X timeline pagination).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct HistoryPage<T> {
    pub messages: Vec<T>,
    pub next_offset_id: Option<i32>,
}

pub struct HistoryPages<'a, B: ChatBackend> {
    backend: &'a B,
    peer: PeerRefData,
    query: HistoryQuery,
}

impl<'a, B: ChatBackend> HistoryPages<'a, B> {
    /// Returns None ONLY when the upstream server yields no further pagination tokens.
    pub async fn next_page(&mut self) -> Result<Option<Vec<MessageSummary>>, EngineError> {
        let page = self.backend.get_history_page(&self.peer, self.query).await?;
        
        if let Some(next_id) = page.next_offset_id {
            // Guard against infinite server loops where pagination stalls
            if next_id <= 0 || (self.query.offset_id != 0 && next_id >= self.query.offset_id) {
                return Err(EngineError::Protocol("Pagination cursor failed to advance".into()));
            }
            self.query.offset_id = next_id;
            self.query.offset_date = 0; // Prevent skipping same-timestamp records
            self.query.add_offset = 0;
            return Ok(Some(page.messages));
        }
        
        Ok(None) // True EOF
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inferring pagination termination from filtered domain batch size.
let messages = fetch_history(offset).await?;
if messages.is_empty() {
    // BUG: If all messages in this batch were service messages that were dropped,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:21.120Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620381120",
    "title": "Cursor-Preserving Stream Pagination Over Filtered Remote Sets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d148a19ca6e96489f15bd1b5d503254f61a8163190e4b0ce91840e3e5ae3972e"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:21.120Z"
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
  "auth_token": "050a434296b6ebb14e5c133e99614af22593019c9228a2dbdc728813525e96c0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
