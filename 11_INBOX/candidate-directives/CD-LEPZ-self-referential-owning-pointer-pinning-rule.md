# Candidate Directive: [CD-LEPZ] Self-Referential Owning Pointer Pinning Rule

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db-connector-x-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:48.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sfu-db-connector-x-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db-connector-x-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:48.406Z`  
> **Learning ID**: `LEARN-EVO-sfu-db-connector-x-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When creating a self-referential handle where an owned data structure (e.g., database connection, prepared statement, or mmap) must be stored in the same lifetime boundary as an iterator/cursor that references it, you **MUST NOT** store the owner in `Box<T>` while the handle holds a reference to it. You **MUST** leak the `Box` into a raw pointer via `Box::leak`, hold it via `NonNull<T>`, ensure moves of the container only relocate the pointer, and explicitly reconstruct the `Box` in `Drop` after the handle is dropped.

**WHY**:
Holding an active borrow (`&T` or `&mut T`) derived from a `Box<T>` while moving the containing struct violates Rust's aliasing model (`noalias` LLVM parameter attribute emitted on `Box`). Moving the outer struct triggers undefined behavior under Stacked Borrows / Tree Borrows because moving a `Box` asserts unique ownership and invalidates all outstanding pointers derived from it (RUSTSEC-2022-0040).

**WHEN TO APPLY**:
Apply when designing database cursors, zero-copy deserializers, or FFI wrappers where a parent resource must co-exist with a child borrow inside a single struct passing across thread boundaries or function returns.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::mem::ManuallyDrop;
use std::ops::{Deref, DerefMut};
use std::ptr::NonNull;

pub struct SafeOwningHandle<O, H> {
    handle: ManuallyDrop<H>,
    owner: NonNull<O>,
}

impl<O, H> SafeOwningHandle<O, H> {
    pub fn new<F>(owner: Box<O>, constructor: F) -> Self
    where
        F: FnOnce(*const O) -> H,
    {
        // 1. Relinquish unique Box assertion by leaking to a stable heap address
        let raw_ptr = Box::leak(owner);
        let non_null = NonNull::new(raw_ptr).expect("Box::leak returned null");
        
        // 2. Initialize the borrowing handle from the raw stable address
        let handle = constructor(non_null.as_ptr());
        
        Self {
            handle: ManuallyDrop::new(handle),
            owner: non_null,
        }
    }
}

impl<O, H: Deref> Deref for SafeOwningHandle<O, H> {
    type Target = H::Target;
    #[inline(always)]
    fn deref(&self) -> &Self::Target {
        &self.handle
    }
}

impl<O, H: DerefMut> DerefMut for SafeOwningHandle<O, H> {
    #[inline(always)]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:48.551Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410148551",
    "title": "Self-Referential Owning Pointer Pinning Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db-connector-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3ab49af105dcd856f2ba7e21e6d785388a3d6d994030e1df136709ec74bafa95"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:48.551Z"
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
  "auth_token": "eb4f03a62ecfdbe02462a1c5235700ab308844f36a182023e34cb9646713100f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
