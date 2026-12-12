# Candidate Directive: [CD-EOPA] Seekable Binary Search Termination via Lookahead Window Matching

<!-- PROVENANCE_START
{
  "source_repository": "medialab-xan-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T10:15:52.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-medialab-xan-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab-xan-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T10:15:52.135Z`  
> **Learning ID**: `LEARN-EVO-medialab-xan-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing binary search on unsized, variable-length record streams on disk (e.g., unindexed CSV/TSV files), the midpoint jump step MUST NOT search for record boundaries across the entire partition when `next_mid.abs_diff(mid) <= seeker.lookahead_len()`. It MUST terminate the logarithmic jumping phase and transition to a bounded sequential forward scan.

**WHY**:
In variable-length text records, seeking to an arbitrary byte offset `mid = (lo + hi) / 2` frequently lands in the middle of a UTF-8 character or record field. The seeker must scan forward up to a maximum lookahead buffer size to locate the next newline delimiter (`\n`). When the remaining binary search interval is smaller than or equal to the lookahead window, subsequent jumps oscillate within the same record or jump past candidate records, producing infinite loop cycles or corrupted midpoint estimates.

**WHEN TO APPLY**:
Apply to any logarithmic binary search or bisection algorithm operating directly on raw byte streams without persistent secondary index structures.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In bisection / binary search engines (e.g., cmd/bisect.rs)
pub fn bisect_byte_stream<F>(
    seeker: &mut Seeker,
    target_value: &Value,
    cmp_fn: F,
) -> Result<u64, Box<dyn std::error::Error>>
where
    F: Fn(&Value, &Value) -> std::cmp::Ordering,
{
    let mut lo = seeker.first_record_position();
    let mut hi = seeker.stream_len();
    let lookahead = seeker.lookahead_len();

    while lo < hi {
        let mid = (lo + hi) / 2;

        match seeker.find_record_after(mid)? {
            Some((pos, record)) => {
                let cell_value = record.extract_key()?;
                match cmp_fn(&cell_value, target_value) {
                    std::cmp::Ordering::Less => {
                        lo = mid + 1;
                    }
                    _ => {
                        hi = mid;
                    }
                }

                let next_mid = (lo + hi) / 2;
                // Invariant termination: stop jumps once interval collapses into lookahead limit
                if next_mid.abs_diff(mid) <= lookahead {
                    break;
                }
            }
            None => {
                return Err(format!("Seeker lookahead exceeded at pos {mid}").into());
            }
        }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T10:15:52.438Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797070552438",
    "title": "Seekable Binary Search Termination via Lookahead Window Matching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab-xan-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e45d7ef2e40556a1727aacdeb5b8b70171a91e0c2db3f0d0dcda94db57c23fea"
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
        "Harvested/verified timestamp recorded: 2026-12-12T10:15:52.438Z"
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
  "auth_token": "fa03e4b1a5334c5d316c555e7f2f2fd72b289fc6576eea58d214ddbfc1baac4d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
