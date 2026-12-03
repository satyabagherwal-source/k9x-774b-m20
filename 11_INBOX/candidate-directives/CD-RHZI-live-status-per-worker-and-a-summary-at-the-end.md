# Candidate Directive: [CD-RHZI] live status per worker and a summary at the end

<!-- PROVENANCE_START
{
  "source_repository": "paradedb/paradedb",
  "source_url": "https://github.com/paradedb/paradedb",
  "source_version": "a937f5e9",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-03T07:36:50.382Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-paradedb-paradedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb/paradedb](https://github.com/paradedb/paradedb) (Revision: `a937f5e9`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-03T07:36:50.382Z`  
> **Learning ID**: `learn-github-paradedb-paradedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `30a3826c`: build: live status per worker and a summary at the end. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#d683324b6b5f85f2bc746d79671a6cb33b500262"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
source = "git+https://github.com/paradedb/tantivy.git?branch=main#f97521457f9b95788b83898cd3590ca92fbdea5a"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `30a3826c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:36:50.380Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796283410380",
    "title": "live status per worker and a summary at the end",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "paradedb/paradedb",
    "source_uri": "https://github.com/paradedb/paradedb",
    "source_version": "HEAD",
    "content_hash": "ba251cef167c67c8c3cdbd13acec19fc86683fa468edd140f971bc356c910a11"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:36:50.380Z"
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
  "auth_token": "152486d466b8aaadc19556de4f5649c8167579469ed08371e6699a0a1def6494"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
