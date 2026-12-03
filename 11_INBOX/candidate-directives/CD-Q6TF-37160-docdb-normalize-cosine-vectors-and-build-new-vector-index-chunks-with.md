# Candidate Directive: [CD-Q6TF] [#37160] DocDB: Normalize cosine vectors and build new vector index chunks with

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte/yugabyte-db",
  "source_url": "https://github.com/yugabyte/yugabyte-db",
  "source_version": "f161acfb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-03T18:47:40.035Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yugabyte-yugabyte-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) (Revision: `f161acfb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-03T18:47:40.035Z`  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/yb/ann_methods/vector_lsm-test.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cd4419c1`: [#37160] DocDB: Normalize cosine vectors and build new vector index chunks with inner product. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/yb/ann_methods/vector_lsm-test.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
#include <optional>
#include "yb/util/strongly_typed_bool.h"
YB_STRONGLY_TYPED_BOOL(NormalizeVectors);

Result<size_t> NumChunks(const std::string& storage_dir) {
  return VERIFY_RESULT(LoadAliveManifestChunks(Env::Default(), storage_dir)).size();
}

// The number of chunks with VectorLSMChunkPB::vectors_normalized.
Result<size_t> NumNormalizedChunks(const std::string& storage_dir) {
  size_t result = 0;
  for (const auto& chunk : VERIFY_RESULT(LoadAliveManifestChunks(Env::Default(), storage_dir))) {
    result += chunk.vectors_normalized();
  }
  return result;
}

  // Inserts inserted_entries_[begin, end) in blocks of block_size.
  Status InsertEntryRange(FloatVectorLSM& lsm, size_t begin, size_t end, size_t block_size);

  void VerifyVectorLSM(FloatVectorLSM& lsm, size_t dimensions, float distance_tolerance = 0);
      FloatVectorLSM& lsm, const FloatVectorLSM::Vector& query_vector, size_t max_num_results,
      float distance_tolerance = 0);
  // Passed by OpenVectorLSM as VectorLSMOptions::normalize_vectors, with the inner product traits
  // as DocDB does for cosine. Without a value, the LSM gets no such traits, like an older binary.
  std::optional<NormalizeVectors> normaliz
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
  void VerifyVectorLSM(FloatVectorLSM& lsm, size_t dimensions);
      FloatVectorLSM& lsm, const FloatVectorLSM::Vector& query_vector, size_t max_num_results);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cd4419c1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T18:47:40.033Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796323660033",
    "title": "[#37160] DocDB: Normalize cosine vectors and build new vector index chunks with",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte/yugabyte-db",
    "source_uri": "https://github.com/yugabyte/yugabyte-db",
    "source_version": "HEAD",
    "content_hash": "b75eec73fab16c333aa111b60e82b60bf853399e16c120b7e220b97e6e88272a"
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
        "Harvested/verified timestamp recorded: 2026-12-03T18:47:40.033Z"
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
  "auth_token": "26072b3711cc5ffd4990d3175e12050e72002457998bee77af95673d4bf11327"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
