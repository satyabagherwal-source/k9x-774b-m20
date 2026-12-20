# Candidate Directive: [CD-R7V0] harden mpsc ordering, docs, and drop/len tests

<!-- PROVENANCE_START
{
  "source_repository": "Xudong-Huang/may",
  "source_url": "https://github.com/Xudong-Huang/may",
  "source_version": "e2398fce",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T11:34:58.188Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xudong-huang-may",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Xudong-Huang/may](https://github.com/Xudong-Huang/may) (Revision: `e2398fce`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T11:34:58.188Z`  
> **Learning ID**: `learn-github-xudong-huang-may`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `may_queue/src/mpsc.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a58b531a`: queue): harden mpsc ordering, docs, and drop/len tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `may_queue/src/mpsc.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 6;
            // mark the data ready; the release store publishes the value
        // Release so concurrent `len` loads see this head position only after
        // the matching tail index (and thus the popped slot) is visible.
            .store((pop_index + 1) & INDEX_MASK, Ordering::Release);
        // Release pairs with `len`'s acquire load of the head index.
        self.head.index.store(new_index, Ordering::Release);
    /// The returned `SmallVec` stores up to `BLOCK_SIZE` values inline, so
    /// calling this with a large `T` on a small stack can use
    /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
    ///
    /// If the head slot has not been published yet, this may spin until the
    /// producer(s) that reserved the current block's slots publish them.
    ///
        // Release pairs with `len`'s acquire load of the head index.
        self.head.index.store(new_index, Ordering::Release);
    /// Get an approximate number of elements in the queue.
    ///
    /// The head and tail indices are not snapshotted atomica
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// block mask
const BLOCK_MASK: usize = BLOCK_SIZE - 1;
// block shift
const BLOCK_SHIFT: usize = 6;
            std::sync::atomic::fence(Ordering::Release);
            // mark the data ready
            .store((pop_index + 1) & INDEX_MASK, Ordering::Relaxed);
        self.head.index.store(new_index, Ordering::Relaxed);
        self.head.index.store(new_index, Ordering::Relaxed);
    /// get the size of queue
    /// if the queue is empty
        //  pop all the element to make sure the queue is empty
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a58b531a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:34:58.186Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797766498186",
    "title": "harden mpsc ordering, docs, and drop/len tests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Xudong-Huang/may",
    "source_uri": "https://github.com/Xudong-Huang/may",
    "source_version": "HEAD",
    "content_hash": "fe9252520b770fea89f6ccb6af3df95118b89d1ef3ae9610c722125a4edbe88b"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:34:58.186Z"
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
  "auth_token": "53f956a590378a44b2eaa38ef67cde8342fc1a8c5da75a318c013c6f592e3e60"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
