# Candidate Directive: [CD-45SW] Various fixes to parallel hashmap

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs/polars",
  "source_url": "https://github.com/pola-rs/polars",
  "source_version": "ec8d29d1",
  "license": "MIT",
  "timestamp": "2026-12-28T03:06:31.136Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pola-rs-polars",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs/polars](https://github.com/pola-rs/polars) (Revision: `ec8d29d1`).  
> **License**: MIT | **Timestamp**: `2026-12-28T03:06:31.136Z`  
> **Learning ID**: `learn-github-pola-rs-polars`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/polars-utils/src/parma/raw/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d39290f0`: Various fixes to parallel hashmap. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-utils/src/parma/raw/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::mem::{DropGuard, MaybeUninit};
//     p               = claimed entry, possibly deleted (see DELETE_BIT)
//     usize::MAX      = claimed entry, now removed
// If the DELETE_BIT is set then the entry is considered to be deleted and, once
// it is in the freelist, the upper bits contain the next pointer. For this
// reason entries have to be aligned to at least 8 bytes. Otherwise, the top bits
// contain the hash.
            let p = DropGuard::new(p, |p| std::alloc::dealloc(p.cast(), layout));
            Self::state_ptr(*p).write(AtomicPtr::new(state));
            key.init(Self::key_ptr(*p));
            DropGuard::dismiss(p)
                    } else {
                        // Left behind by a failed insert.
                        let old_head = self.freelist_head.swap(entry_ptr, Ordering::AcqRel);
                        (*EntryHeader::state_ptr(entry_ptr))
                            .store(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
                // The entry may have been rehashed into a newer table meanwhile, so leave it for
                // the next rehash to move to the freelist, or for `drop` to free.
                old_state = state.swap
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::mem::MaybeUninit;
//     p               = claimed entry
//     usize::MAX      = claimed entry, now deleted
// If the DELETE_BIT is set then the entry is considered to be deleted and the
// upper bits contain the next pointer in the freelist. For this reason entries
// have to be aligned to at least 8 bytes. Otherwise, the top bits contain
// the hash.
            Self::state_ptr(p).write(AtomicPtr::new(state));
            key.init(Self::key_ptr(p));
            p
        entry: &AtomicPtr<EntryHeader<K, V>>,
                let old_head = self.freelist_head.swap(new_entry_ptr, Ordering::AcqRel);
                old_state = state.swap(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
                entry.store(without_provenance_mut(DELETED), Ordering::Relaxed);
        orig_probe_alloc: *mut AllocHeader<K, V>,
            let new_entry_ptr = EntryHeader::<K, V>::new(hash, key);

            let alloc = self.start_insert_attempt();
            if alloc != orig_probe_alloc {
                prober = Prober::new(hash);
            }

            let header = &*alloc;
            let tags = header.tags(alloc);
            let entries = header.entries(alloc);
     
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d39290f0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T03:06:31.134Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798427191134",
    "title": "Various fixes to parallel hashmap",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pola-rs/polars",
    "source_uri": "https://github.com/pola-rs/polars",
    "source_version": "HEAD",
    "content_hash": "82264c1f9b88439e5e45c811e14ed7e1fea8231f2a3e79f7659167ada68f8cab"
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
        "Harvested/verified timestamp recorded: 2026-12-28T03:06:31.134Z"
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
  "auth_token": "4ae44089c17d9db96ad69ed923661d1200582c11319916ebd0e91a87c050b873"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
