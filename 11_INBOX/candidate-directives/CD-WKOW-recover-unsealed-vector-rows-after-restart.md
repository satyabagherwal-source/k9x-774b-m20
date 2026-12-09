# Candidate Directive: [CD-WKOW] recover unsealed vector rows after restart

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "84a783a8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T16:14:41.600Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `84a783a8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T16:14:41.600Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rust_engine/crates/catalog/src/layout.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `84a783a8`: storage): recover unsealed vector rows after restart. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/catalog/src/layout.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    let mut batch = Vec::with_capacity(5);
        batch.push((
            seg_key.into_bytes(),
            Some(paired_ts.to_string().into_bytes()),
        ));
        if !batch.is_empty() {
            store.atomic_batch(&batch)?;
        }
        return Ok(batch.len());
    batch.push((id_key.into_bytes(), Some(value)));
    batch.push((key.into_bytes(), Some(value.into_bytes())));
        batch.push((
            next_key.into_bytes(),
            Some((chunk.chunk_id + 1).to_string().into_bytes()),
        ));
    // Finish reading the digest before publishing anything. An error on this
    // read or the final write leaves the whole chunk available for retry.
    batch.push((
        coverage_key.into_bytes(),
        Some(encode_index_coverage(&covered).into_bytes()),
    ));
    store.atomic_batch(&batch)?;
    Ok(batch.len())
    // A replacement can retain the same IDs while changing their row ranges.
    // Invalidate the old digest in the batch that publishes the new records.
    batch.push((
        index_coverage_key(&set.db_id, &set.table_id, &idx_str, segment).into_bytes(),
        None,
    ));
    /// Full-text term postings, or the optional physical slot coun
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    let mut written = 0usize;
        store.put(seg_key.as_bytes(), paired_ts.to_string().as_bytes())?;
        written += 1;
        return Ok(written);
    store.put(id_key.as_bytes(), &value)?;
    written += 1;
    store.put(key.as_bytes(), value.as_bytes())?;
    written += 1;
        store.put(
            next_key.as_bytes(),
            (chunk.chunk_id + 1).to_string().as_bytes(),
        )?;
        written += 1;
    // [`index_coverage_key`] follows the append: the digest names the chunks and
    // their offsets, so a seal that did not extend it would leave a restart
    // believing the segment covers less than it does - a gap it would then fill
    // with rows that are already indexed. Read-modify-write under the same
    // transaction that writes the record, so the two cannot disagree for longer
    // than a failed commit; a digest that is absent or unreadable is simply left
    // absent, and the reader falls back to the records.
    store.put(
        coverage_key.as_bytes(),
        encode_index_coverage(&covered).as_bytes(),
    )?;
    written += 1;
    Ok(written)
    /// `(term, row)` postings; only full-text chunks fill it.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `84a783a8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T16:14:41.598Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796832881598",
    "title": "recover unsealed vector rows after restart",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "infiniflow/infinity",
    "source_uri": "https://github.com/infiniflow/infinity",
    "source_version": "HEAD",
    "content_hash": "4a35ab216d17f6cc73d4a124648e53f7b12acd55590152df27a7b99c3e32a0ae"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T16:14:41.598Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "feb25e2d525c897bec1ded5f98b9348d2fbfccf1670d9ef6a6d7e02f1e90cb52"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
