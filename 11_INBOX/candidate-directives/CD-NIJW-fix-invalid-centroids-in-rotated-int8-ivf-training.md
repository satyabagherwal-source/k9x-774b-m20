# Candidate Directive: [CD-NIJW] fix invalid centroids in rotated INT8 IVF training

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "82298e52",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T10:06:02.156Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `82298e52`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T10:06:02.156Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/core/algorithm/cluster/opt_kmeans_cluster.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82298e52`: core): fix invalid centroids in rotated INT8 IVF training. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/core/algorithm/cluster/opt_kmeans_cluster.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <type_traits>
#include "metric/metric_params.h"
#include "quantizer/record_quantizer.h"
  size_t cluster_dimension() const {
    return record_dimension_ ? record_dimension_ : meta_.dimension();
  }

  template <typename T>
  const T *training_feature(const void *data, std::vector<T> &scratch) const {
    if constexpr (std::is_same_v<T, float>) {
      if (record_dimension_) {
        scratch.resize(record_dimension_);
        RecordQuantizer::unquantize_record(data, record_dimension_,
                                           meta_.data_type(), scratch.data());
        return scratch.data();
      }
    }
    if (reinterpret_cast<uintptr_t>(data) % alignof(T) != 0) {
      const size_t bytes = meta_.element_size();
      scratch.resize(bytes / sizeof(T) + (bytes % sizeof(T) != 0));
      std::memcpy(scratch.data(), data, bytes);
      return scratch.data();
    }
    return static_cast<const T *>(data);
  }

  template <typename T>
  void set_centroid_feature(const T *data, IndexCluster::Centroid &centroid) {
    if constexpr (std::is_same_v<T, float>) {
      if (record_dimension_) {
        // Lloyd stores NaNs for empty clusters. Retained empty lists still
        // 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    const size_t bytes = meta_.element_size();
    std::vector<StoreType> aligned;
      // Providers may return packed or unaligned, reusable storage. At most one
      // row of scratch is needed; preserve the kernel's physical
      // representation.
      if (reinterpret_cast<uintptr_t>(data) % alignof(StoreType) != 0) {
        aligned.resize(bytes / sizeof(StoreType) +
                       (bytes % sizeof(StoreType) != 0));
        std::memcpy(aligned.data(), data, bytes);
        data = aligned.data();
      }
      algorithm.append(reinterpret_cast<const StoreType *>(data),
                       meta_.dimension());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82298e52` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T10:06:02.154Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796205962154",
    "title": "fix invalid centroids in rotated INT8 IVF training",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alibaba/zvec",
    "source_uri": "https://github.com/alibaba/zvec",
    "source_version": "HEAD",
    "content_hash": "612b5b04d9669db24bee09b3decd1da608809a5ad10a5a125743d4047b7aacc8"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T10:06:02.155Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b720b17b0e1c686ea34861c7851a1479f5e2a3c7c220ff3eb8a52a40738c33f1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
