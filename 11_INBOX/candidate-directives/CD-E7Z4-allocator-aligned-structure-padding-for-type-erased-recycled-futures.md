# Candidate Directive: [CD-E7Z4] Allocator-Aligned Structure Padding for Type-Erased Recycled Futures

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:56:51.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:56:51.979Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing custom object pools or slab recyclers for heap-allocated type-erased async futures (`CallPool`, `BoxFuture`), the layout calculation MUST inspect whether the type's size and alignment miss the fast-path size classes of the target allocator (such as `mimalloc`). If allocating `size` aligned to `align` forces the allocator into an aligned-allocation slow path via `size + align - 1 > class_size`, the framework MUST apply compile-time padding (`Padded<F>`) to shift the structure into the next allocation class.

**WHY**:
Hardened and high-performance memory allocators (like `mimalloc` or `jemalloc`) route power-of-two size classes through thread-local free-list bins. When a structure's size exactly equals the class size but requires an alignment offset, the allocation expression `size + align - 1` spills into the subsequent size class. As a result, freed blocks are never returned to the original size bin, permanently bypassing the thread-local fast path and imposing global lock or multi-page overhead on every task allocation.

**WHEN TO APPLY**:
- Task schedulers, async runtime future boxes, and custom future pool allocators.
- High-frequency RPC call futures where futures are pinned and polled sequentially.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::alloc::Layout;
use std::mem::{align_of, size_of, MaybeUninit};

#[repr(C)]
pub struct Padded<F> {
    pub _fut: F,
    pub _pad: MaybeUninit<[u8; 8]>,
}

pub const fn mi_class_size(size: usize) -> usize {
    const WORD: usize = size_of::<usize>();
    let words = size.div_ceil(WORD);
    if words == 0 {
        WORD
    } else if words <= 8 {
        words * WORD
    } else {
        let step = 1 << ((words - 1).ilog2() - 2);
        words.next_multiple_of(step) * WORD
    }
}

pub const fn misses_aligned_fast_path(size: usize, align: usize) -> bool {
    const SMALL_MAX: usize = 128 * size_of::<usize>();
    if align <= 1 || align > size || size > SMALL_MAX {
        return false;
    }
    let class = mi_class_size(size);
    !class.is_power_of_two() && (size + align - 1 > class)
}

pub const fn needs_padding<F>() -> bool {
    misses_aligned_fast_path(size_of::<F>(), align_of::<F>())
        && !misses_aligned_fast_path(size_of::<Padded<F>>(), align_of::<Padded<F>>())
}

pub const fn block_layout<F>() -> Layout {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:52.191Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764212191",
    "title": "Allocator-Aligned Structure Padding for Type-Erased Recycled Futures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs-ntex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "76ba3a0a99f1589247b785a5629d9cf8354ef3b5818db395444c81424b73e493"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:52.191Z"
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
  "auth_token": "774f9f2f61c17abf02994968fc13e599d8efb1cd98c32cc65507696bcbee38e7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
