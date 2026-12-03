# Candidate Directive: [CD-9KNG] Pin zgx with Linux Wayland popup placement and lifecycle fixes

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T21:22:42.342Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T21:22:42.342Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/zgx/Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e0405d4f`: Pin zgx with Linux Wayland popup placement and lifecycle fixes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/zgx/Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "git+https://github.com/zeronsh/zgx?rev=95e8d09ea1d50ac2e2a59e2384d5360168998659#95e8d09ea1d50ac2e2a59e2384d5360168998659"
source = "gi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "git+https://github.com/zeronsh/zgx?rev=b9e744dddf5f05affba571f0c69aa579c34e1e3a#b9e744dddf5f05affba571f0c69aa579c34e1e3a"
source = "gi
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e0405d4f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T21:22:42.504Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796332962503",
    "title": "Pin zgx with Linux Wayland popup placement and lifecycle fixes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh-zeron-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2dd0b2f39713163e195a4dc80652fcb8d590dbeb8c44d64bee15b1a5dd9e2398"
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
        "Harvested/verified timestamp recorded: 2026-12-03T21:22:42.504Z"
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
  "auth_token": "fc4293d7c05b61ecaf59aa046c54dad7a4a605335ad816f781029c67dc858fd3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
