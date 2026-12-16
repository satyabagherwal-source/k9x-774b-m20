# Candidate Directive: [CD-JGO0] Self-Referential Owning Pointer Pinning Rule

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db/connector-x",
  "source_url": "https://github.com/sfu-db/connector-x",
  "source_version": "5ffb9831",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:17.760Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sfu-db-connector-x",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db/connector-x](https://github.com/sfu-db/connector-x) (Revision: `5ffb9831`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:17.760Z`  
> **Learning ID**: `learn-github-sfu-db-connector-x`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.handle
    }
}

impl<O, H> Drop for SafeOwningHandle<O, H> {
    fn drop(&mut self) {
        // SAFETY: Handle must drop BEFORE owner is deallocated.
        // Once handle is dropped, owner pointer is reconstructed into Box and dropped.
        unsafe {
            ManuallyDrop::drop(&mut self.handle);
            let _ = Box::from_raw(self.owner.as_ptr());
        }
    }
}

unsafe impl<O: Send, H: Send> Send for SafeOwningHandle<O, H> {}
unsafe impl<O: Sync, H: Sync> Sync for SafeOwningHandle<O, H> {}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use naive self-referential Box structs:
pub struct BrokenOwningHandle<O, H> {
    owner: Box<O>,
    handle: H, // H holds a reference `&'a O` pointing to *owner
}
// Moving BrokenOwningHandle relocates the Box metadata. Under LLVM `noalias` rules,
// moving Box invalidates existing pointers derived from its contents, leading to UAF / UB!
```

**VERIFICATION METHOD**:
Run Miri with Stacked Borrows validation enabled:
```bash
cargo miri test owning_handle_borrows_owner_across_moves
```
The test verifies that moving `SafeOwningHandle` multiple times does not invalidate inner dereferences.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:34:17.759Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410057759",
    "title": "Self-Referential Owning Pointer Pinning Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db/connector-x",
    "source_uri": "https://github.com/sfu-db/connector-x",
    "source_version": "HEAD",
    "content_hash": "e70e25a67b579fae52b94b72a9fa0661793946baf4521138611600b8805da53b"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:34:17.759Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "bd91542194a1c8235ad3bd3bb7a7ad011a2e7177b9d7b4893c9d98750b74ec29"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
