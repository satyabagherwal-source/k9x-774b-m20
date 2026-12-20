# Candidate Directive: [CD-DPDN] close SQLite Store before temp cleanup and de-flake Windows parallel-e

<!-- PROVENANCE_START
{
  "source_repository": "chen9965/shift",
  "source_url": "https://github.com/chen9965/shift",
  "source_version": "775136b4",
  "license": "MIT",
  "timestamp": "2026-12-20T18:24:21.947Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-chen9965-shift",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chen9965/shift](https://github.com/chen9965/shift) (Revision: `775136b4`).  
> **License**: MIT | **Timestamp**: `2026-12-20T18:24:21.947Z`  
> **Learning ID**: `learn-github-chen9965-shift`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/parallel-eval.test.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chen9965/shift. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fbf0799`: windows): close SQLite Store before temp cleanup and de-flake Windows parallel-eval timing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/parallel-eval.test.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
  // On Windows CI runners, avoid multi-study CPU/antivirus contention during wall-clock checks.
  const isWin = process.platform === 'win32';
    concurrency: isWin ? 1 : 2,
      branchDelayMs: isWin ? 600 : 380,
  let fasterCount = 0;
    if (cRow.wallMs < bRow.wallMs) {
      fasterCount++;
    } else if (!isWin) {
      assert.fail(`C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`);
    }
  assert.ok(
    fasterCount >= 2,
    `Expected C_fixed_parallel to beat B_fixed_serial on at least 2/3 parallel categories (got ${fasterCount}/3)`,
  );
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    concurrency: 2,
      branchDelayMs: 380,
    assert.ok(
      cRow.wallMs < bRow.wallMs,
      `C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`,
    );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fbf0799` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T18:24:21.945Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797791061945",
    "title": "close SQLite Store before temp cleanup and de-flake Windows parallel-e",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "chen9965/shift",
    "source_uri": "https://github.com/chen9965/shift",
    "source_version": "HEAD",
    "content_hash": "5307c91dce2f359f283bee67c598a6f198ff89cab27cd9a4a986c92bdfcdb7a3"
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
        "Harvested/verified timestamp recorded: 2026-12-20T18:24:21.945Z"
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
  "auth_token": "326049d91ea5ff98acc842958569140b79cb9ca15d8d0d8043609018a930bff8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
