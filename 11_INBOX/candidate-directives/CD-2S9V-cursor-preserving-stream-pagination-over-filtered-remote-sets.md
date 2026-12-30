# Candidate Directive: [CD-2S9V] Cursor-Preserving Stream Pagination Over Filtered Remote Sets

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "561a0d32",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T08:44:42.787Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `561a0d32`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T08:44:42.787Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    // the crawler stops here, completely missing the remaining 10,000 messages.
    return Ok(Done);
}
```

**VERIFICATION METHOD**:
Mock Telegram cluster test: Seed a channel with 20 consecutive `ServiceMessage` entries bounded by valid media messages. Run `chat export`. Assert that the exporter makes the required intermediate RPC calls, advances the raw cursor, and outputs all media without early termination.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:44:42.786Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620282786",
    "title": "Cursor-Preserving Stream Pagination Over Filtered Remote Sets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "214c63c661b15d9e078a34b7622e5edb6e1d17237f4a9a0c1b93a2cb8a48fd05"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:44:42.786Z"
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
  "auth_token": "028d413b11f4f9001594e13d0f1c789215c06b67509e2daa0bf41ab6b7369408"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
