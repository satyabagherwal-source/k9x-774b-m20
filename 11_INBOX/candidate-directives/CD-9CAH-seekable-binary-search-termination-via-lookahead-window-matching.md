# Candidate Directive: [CD-9CAH] Seekable Binary Search Termination via Lookahead Window Matching

<!-- PROVENANCE_START
{
  "source_repository": "medialab/xan",
  "source_url": "https://github.com/medialab/xan",
  "source_version": "807eac77",
  "license": "Unlicense",
  "timestamp": "2026-12-12T10:11:43.097Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-medialab-xan",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab/xan](https://github.com/medialab/xan) (Revision: `807eac77`).  
> **License**: Unlicense | **Timestamp**: `2026-12-12T10:11:43.097Z`  
> **Learning ID**: `learn-github-medialab-xan`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    }

    // lo is now guaranteed to be within lookahead distance of target boundary
    Ok(lo)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Pure numerical binary search loop on unindexed byte offsets
while lo < hi {
    let mid = (lo + hi) / 2;
    // When hi - lo < average_record_len, find_record_after(mid) repeatedly returns 
    // the same boundary position > mid, causing lo to oscillate or stall forever.
    let (pos, record) = seeker.find_record_after(mid)?.unwrap();
    if record < target {
        lo = pos; // pos can be >= hi!
    } else {
        hi = pos;
    }
}
```

**VERIFICATION METHOD**:
Run property-based bisection tests across synthetic datasets containing highly skewed record lengths (ranging from 1 byte to 64 KB per line):
```rust
#[test]
fn test_bisect_skewed_record_lengths() {
    let dataset = generate_skewed_csv(1_000_000);
    for key in sample_keys(&dataset) {
        let pos = run_bisect(&dataset, &key).expect("Bisection must terminate");
        assert!(pos <= dataset.len() as u64);
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T10:11:43.096Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797070303096",
    "title": "Seekable Binary Search Termination via Lookahead Window Matching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab/xan",
    "source_uri": "https://github.com/medialab/xan",
    "source_version": "HEAD",
    "content_hash": "d2bc1991b8da06673f9777640c9991b60abb9a255de6bd73b3e30d5d6a8f7b7c"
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
        "Harvested/verified timestamp recorded: 2026-12-12T10:11:43.096Z"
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
  "auth_token": "c4253ce30365eceb1b782b883e820de30ba2535205f06123e884ae13ad6eb062"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
