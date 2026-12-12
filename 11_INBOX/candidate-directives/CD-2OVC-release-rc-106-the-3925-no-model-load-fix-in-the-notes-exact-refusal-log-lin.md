# Candidate Directive: [CD-2OVC] release(rc.106): the #3925 no-model-load fix in the notes; exact refusal log lin

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org/xerj",
  "source_url": "https://github.com/xerj-org/xerj",
  "source_version": "3067f6fa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T21:18:23.592Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xerj-org-xerj",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org/xerj](https://github.com/xerj-org/xerj) (Revision: `3067f6fa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T21:18:23.592Z`  
> **Learning ID**: `learn-github-xerj-org-xerj`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d9cc5cb7`: release(rc.106): the #3925 no-model-load fix in the notes; exact refusal log line; 199 PRs; main 6abd8ee2 at the cut. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
**rc.106: 199 merged pull requests since rc.105, 50 of them product
  gate host). A create or mapping update without a `semantic_text` field,
  an index with only `dense_vector` fields (created, or opened at startup)
  and `xerj index` into an index without a semantic field load nothing (PR
  #3925). Without network it falls back to lexical for that process
  embedding.mode="auto" to backend "lexical"` on rc.105 and under
  `XERJ_AUTO_NEURAL=0`, and `embedding.mode="lexical"` in its place under
  `--embed-mode lexical`, `embedding.mode = "lexical"` or
  `XERJ_EMBED_MODE=lexical`. Requests to that index answer 503. Nothing is
  deleted: rc.106 with the default opens it again. Indexes without a
  semantic field, and semantic indexes built
  as rc.101-rc.105: public `main` at this cut (`6abd8ee2` plus this release
  which `xerj autoindex` reads before a semantic run, also loads it). A
  create or mapping update without a `semantic_text` field loads nothing,
  and an index with only `dense_vector` fields keeps the lexical embedder,
  as on rc.105 (PR #3925). It runs
- **An index or mapping without a `semantic_text` field no longer loads the neural model (rc.106 respin, PR #3925).**
  I
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
**rc.106: 198 merged pull requests since rc.105, 49 of them product
  gate host). Without network it falls back to lexical for that process
  embedding.mode="auto" to backend "lexical"`, and requests to that index
  answer 503. Nothing is deleted: rc.106 with the default opens it
  again. Indexes without a semantic field, and semantic indexes built
  as rc.101-rc.105: public `main` at this cut (`57b086cc` plus this release
  which `xerj autoindex` reads before a semantic run, also loads it). It runs
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d9cc5cb7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T21:18:23.590Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797110303590",
    "title": "release(rc.106): the #3925 no-model-load fix in the notes; exact refusal log lin",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xerj-org/xerj",
    "source_uri": "https://github.com/xerj-org/xerj",
    "source_version": "HEAD",
    "content_hash": "0d738aa223639ad0d9ded2937b6b032b63ef48ff6d3e7703990194c66d6e7fde"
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
        "Harvested/verified timestamp recorded: 2026-12-12T21:18:23.590Z"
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
  "auth_token": "90910596f143ef0243e6212a445944e27359ec1a49e8935be9c93e804f41b761"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
