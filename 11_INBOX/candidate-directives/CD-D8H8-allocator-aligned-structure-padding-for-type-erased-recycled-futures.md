# Candidate Directive: [CD-D8H8] Allocator-Aligned Structure Padding for Type-Erased Recycled Futures

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs/ntex",
  "source_url": "https://github.com/ntex-rs/ntex",
  "source_version": "e43e5766",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T10:56:06.188Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ntex-rs-ntex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs/ntex](https://github.com/ntex-rs/ntex) (Revision: `e43e5766`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T10:56:06.188Z`  
> **Learning ID**: `learn-github-ntex-rs-ntex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    assert!(size_of::<F>() > 0, "Futures cannot be zero-sized");
    if needs_padding::<F>() {
        Layout::new::<Padded<F>>()
    } else {
        Layout::new::<F>()
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly allocating Layout::new::<F>() in pooling allocators
pub fn bad_allocate_future_block<F>() -> Layout {
    // NEVER ignore allocator class size boundary spill-over when recycling blocks
    Layout::new::<F>()
}
```

**VERIFICATION METHOD**:
Unit test evaluating layout boundaries against size-class models:
```rust
#[test]
fn test_allocator_fast_path_bounds() {
    struct UnfortunateLayout {
        _data: [u8; 48],
        _aligned: u64,
    }
    let layout = block_layout::<UnfortunateLayout>();
    assert!(layout.size() >= size_of::<UnfortunateLayout>());
    assert_eq!(layout.size() % layout.align(), 0);
    assert!(!misses_aligned_fast_path(layout.size(), layout.align()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:06.188Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764166188",
    "title": "Allocator-Aligned Structure Padding for Type-Erased Recycled Futures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs/ntex",
    "source_uri": "https://github.com/ntex-rs/ntex",
    "source_version": "HEAD",
    "content_hash": "9401f9c1af74b238c43a60a99685a6b7ea7f86e14c4d866c94da3ffc428ff50e"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:06.188Z"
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
  "auth_token": "e9c278cd4268421f3f33042cf3f06fd0a72d01eb2a898fd62c4f5171e054b501"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
