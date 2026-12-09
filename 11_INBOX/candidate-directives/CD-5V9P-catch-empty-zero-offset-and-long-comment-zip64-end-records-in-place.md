# Candidate Directive: [CD-5V9P] catch empty zero-offset and long-comment ZIP64 end records in place

<!-- PROVENANCE_START
{
  "source_repository": "xevrion/hatchzip",
  "source_url": "https://github.com/xevrion/hatchzip",
  "source_version": "1382e0b8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T03:46:05.581Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xevrion-hatchzip",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion/hatchzip](https://github.com/xevrion/hatchzip) (Revision: `1382e0b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T03:46:05.581Z`  
> **Learning ID**: `learn-github-xevrion-hatchzip`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/archive/zip.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a7ddd9b9`: core): catch empty zero-offset and long-comment ZIP64 end records in place. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/archive/zip.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let found = zip64_end_for_locator(&mut r, &t, len - want, l).map(|(_, rec)| rec);
    if zip.is_empty() {
        let end_start = match candidates.first() {
            Some(&at) if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) => {
                zip64_end_for_locator(&mut r, &t, base, at - 20)
                    .map_or(base + at as u64, |(o, _)| o)
            }
            Some(&at) => base + at as u64,
            None => 0,
        };
        if end_start > 0 || zip.central_directory_start() > zip.offset() {
            return Ok(Some(
                "this ZIP's index names no entries, yet the file holds data before it, so \
                 extracting it in place would only delete it. Nothing was modified"
                    .into(),
            ));
        }
    }
    let mut from = base;
    for &at in &candidates {
        let claimed = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
            zip64_end_for_locator(&mut r, &t, base, at - 20)
                .and_then(|(end, rec)| end.checked_sub(u64_at(&rec, 40)?))
            u32_at(&t, at + 12).and_then(|s| (base + at as u64).checked_sub(u64::from(s)))
        if let Some(start) = clai
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let found = match zip64_end_in(&t, l) {
            Some(i) => Some(t[i..i + 56].to_vec()),
            None => {
                let loc_at = len - want + l as u64;
                u64_at(&t, l + 8)
                    .filter(|&o| o.checked_add(56).is_some_and(|e| e <= loc_at))
                    .and_then(|o| Some((o, read_at(&mut r, o, 56).ok()?)))
                    .filter(|(o, b)| {
                        u32_at(b, 0) == Some(ZIP64_EOCD)
                            && u64_at(b, 4).and_then(|n| o.checked_add(12)?.checked_add(n))
                                == Some(loc_at)
                    })
                    .map(|(_, b)| b)
            }
        };
    if zip.is_empty() && zip.central_directory_start() > zip.offset() {
        return Ok(Some(
            "this ZIP's index names no entries, yet the file holds data before it, so \
             extracting it in place would only delete it. Nothing was modified"
                .into(),
        ));
    }
    let claimed = |at: usize| -> Option<u64> {
        let (end, size) = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
            let record = zip64_end_in(&t, at - 20)?;
            (record, u
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a7ddd9b9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T03:46:05.578Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796787965578",
    "title": "catch empty zero-offset and long-comment ZIP64 end records in place",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xevrion/hatchzip",
    "source_uri": "https://github.com/xevrion/hatchzip",
    "source_version": "HEAD",
    "content_hash": "ad61098ed8edc6a65f924010eb5f1f3f1ca7aae01c43407ac246b3b56d0fe28d"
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
        "Harvested/verified timestamp recorded: 2026-12-09T03:46:05.578Z"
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
  "auth_token": "efda896a74180a1076cd76760b9017e875bf867dd6e12e528c8e0a32b9f6ff53"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
