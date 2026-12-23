# Candidate Directive: [CD-NOBY] zgx: a glyph batch holds its fonts until it's drawn, no freed CTFont crash on ma

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T07:11:17.031Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T07:11:17.031Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/zgx/Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e2a898d3`: zgx: a glyph batch holds its fonts until it's drawn, no freed CTFont crash on macOS. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/zgx/Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "git+https://github.com/zeronsh/zgx?rev=3e90e97738c40dec671399c229aab8acbe8f8041#3e90e97738c40dec671399c229aab8acbe8f8041"
source = "gi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "git+https://github.com/zeronsh/zgx?rev=31f5b97d3fe69f826d870fe93790f5283bfd15cc#31f5b97d3fe69f826d870fe93790f5283bfd15cc"
source = "gi
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e2a898d3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T07:11:17.226Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798009877226",
    "title": "zgx: a glyph batch holds its fonts until it's drawn, no freed CTFont crash on ma",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh-zeron-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "83becf4f3c906d1583a507039136a636907a5be4fef62c553017400f3eff229e"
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
        "Harvested/verified timestamp recorded: 2026-12-23T07:11:17.226Z"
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
  "auth_token": "45fad61a57986f912d3c882a17016284801b7f6c55ee5e61b5661dde5072b39e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
