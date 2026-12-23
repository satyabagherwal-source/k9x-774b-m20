# Candidate Directive: [CD-NG07] a glyph batch holds its fonts until it's drawn, no freed CTFont crash on ma

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh/zeron",
  "source_url": "https://github.com/zeronsh/zeron",
  "source_version": "1b961e63",
  "license": "MIT",
  "timestamp": "2026-12-23T07:11:06.439Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeronsh-zeron",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh/zeron](https://github.com/zeronsh/zeron) (Revision: `1b961e63`).  
> **License**: MIT | **Timestamp**: `2026-12-23T07:11:06.439Z`  
> **Learning ID**: `learn-github-zeronsh-zeron`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-23T07:11:06.438Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798009866437",
    "title": "a glyph batch holds its fonts until it's drawn, no freed CTFont crash on ma",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh/zeron",
    "source_uri": "https://github.com/zeronsh/zeron",
    "source_version": "HEAD",
    "content_hash": "9821d02ebf48c8d96a5465af267925f8b987971014c47e32ce55b914926b78a5"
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
        "Harvested/verified timestamp recorded: 2026-12-23T07:11:06.438Z"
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
  "auth_token": "4491edcc52886c7d9c3873dec7d0aadb742363b78f35cac1d4c1af848c593f8b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
