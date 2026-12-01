# Candidate Directive: [CD-CZ3J] reject malformed frontend requests without panicking

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "32611bb1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T06:26:13.039Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `32611bb1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T06:26:13.039Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/utils/pgwire/src/pg_message.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2eb7dc3c`: pgwire): reject malformed frontend requests without panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/utils/pgwire/src/pg_message.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// Maximum startup packet size excluding the length word, matching PostgreSQL.
const MAX_STARTUP_PACKET_LENGTH: i32 = 10000;

        if buf.remaining() != 8 {
        let kind = buf.try_get_u8()?;
        ensure_empty(&buf)?;
        let len = read_count(&mut buf, 2)?;
        let param_format_codes = (0..len)
            .map(|_| buf.try_get_i16())
            .collect::<std::result::Result<Vec<_>, _>>()?;
        let len = read_count(&mut buf, 4)?;
                let val_len = buf.try_get_i32()?;
                    Ok(None)
                    let val_len = usize::try_from(val_len).map_err(|_| {
                        Error::new(ErrorKind::InvalidInput, "invalid parameter length")
                    })?;
                    if val_len > buf.remaining() {
                        return Err(Error::new(
                            ErrorKind::InvalidInput,
                            "parameter length exceeds remaining payload",
                        ));
                    }
                    Ok(Some(buf.copy_to_bytes(val_len)))
            .collect::<Result<Vec<_>>>()?;
        let len = read_count(&mut buf, 2)?;
        let result_format_codes = (0..len)
            .map(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if buf.remaining() < 8 {
        let kind = buf.get_u8();
        let len = buf.get_i16();
        let param_format_codes = (0..len).map(|_| buf.get_i16()).collect();
        let len = buf.get_i16();
                let val_len = buf.get_i32();
                    None
                    Some(buf.copy_to_bytes(val_len as usize))
            .collect();
        let len = buf.get_i16();
        let result_format_codes = (0..len).map(|_| buf.get_i16()).collect();
        let max_rows = buf.get_i32();
        let nparams = buf.get_i16();
        let type_ids: Vec<i32> = (0..nparams).map(|_| buf.get_i32()).collect();
        let kind = buf.get_u8();
    pub payload_len: i32,
        let payload_len = len - 4
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2eb7dc3c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T06:26:13.037Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796106373037",
    "title": "reject malformed frontend requests without panicking",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "7cef19fabe15d2c703c39f82cbe164cc4c0f04c3a3479ec719de8e5c1fef38c4"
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
        "Harvested/verified timestamp recorded: 2026-12-01T06:26:13.037Z"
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
  "auth_token": "c991c2309ff61784035265df36fd2b5f73b305558410f7a39a425a1761010b1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
