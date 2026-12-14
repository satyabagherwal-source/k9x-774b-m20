# Candidate Directive: [CD-JLS7] Dynamic Threshold-Based Hybrid Inline Representation for Set Elements

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh-ruff-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:02.221Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-astral-sh-ruff-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh-ruff-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:02.221Z`  
> **Learning ID**: `LEARN-EVO-astral-sh-ruff-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When modeling set-theoretic types or multi-set constraints that undergo high-frequency allocation and subset queries, the data structure MUST implement a tiered storage model:
1. Inline small vector for counts $N \le 4$.
2. Single-allocation ordered set for $5 \le N < 16$.
3. Power-of-two chunked, structural-sharing rope of `Arc` slices for $N \ge 16$.

Direct linear scans MUST be performed on counts $\le 4$; hashing and dynamic heap allocations MUST NOT occur for low-cardinality collections.

**WHY**:
In large-scale codebases, over 85% of intersection and union types contain $\le 4$ elements (e.g., `int | None`, `str & ~None`). Using `FxHashSet` or `FxOrderSet` unconditionally introduces a minimum heap allocation of 64–128 bytes per type node plus bucket indirection overhead. On large projects (e.g., NumPy, PyTorch), this wastes gigabytes of memory and pollutes CPU L1/L2 data caches with sparse hash buckets during relation tests.

**WHEN TO APPLY**:
Type checkers, compiler semantic analyzers, static analyzers, constraint solvers, and rule engines managing set-theoretic types or tag sets.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/ty_python_semantic/src/types/set_theoretic.rs
use smallvec::SmallVec;
use std::sync::Arc;
use rustc_hash::FxBuildHasher;
use ordermap::set::OrderSet;

pub type FxOrderSet<T> = OrderSet<T, FxBuildHasher>;

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum IntersectionElements<'db> {
    /// 1 to 4 elements stored inline on the stack; ZERO heap allocations.
    Short(SmallVec<[Type<'db>; 4]>),
    /// 5 to 15 elements: single flat contiguous set.
    Multiple(Arc<FxOrderSet<Type<'db>>>),
    /// >= 16 elements: chunked structural sharing for incremental subtraction/extension.
    Shared(Vec<Arc<FxOrderSet<Type<'db>>>>),
}

impl<'db> IntersectionElements<'db> {
    pub const MAX_LINEAR_LEN: usize = 4;
    pub const MIN_SHARED_LEN: usize = 16;

    pub fn contains(&self, target: &Type<'db>) -> bool {
        match self {
            Self::Short(elements) => {
                // Linear scan: 4 pointer comparisons faster than hash calculation
                elements.contains(target)
            }
            Self::Multiple(set) => set.contains(target),
            Self::Shared(chunks) => chunks.iter().any(|chunk| chunk.contains(target)),
        }
    }
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:23:02.407Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243782407",
    "title": "Dynamic Threshold-Based Hybrid Inline Representation for Set Elements",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh-ruff-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "165f98ad1a50d0ea693d5cbdcd0a71218b2a8f5a61663ad8e3db80c222356cba"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T10:23:02.407Z"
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
  "auth_token": "0ff7e1eca5f529733b1e259089c8437e79b084d806c5cc8f1abbeca91d434818"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
