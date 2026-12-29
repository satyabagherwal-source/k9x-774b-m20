# Candidate Directive: [CD-XITZ] fix lazy head-block init data race found by Miri

<!-- PROVENANCE_START
{
  "source_repository": "Xudong-Huang/may",
  "source_url": "https://github.com/Xudong-Huang/may",
  "source_version": "592a8cad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T12:08:54.167Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xudong-huang-may",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Xudong-Huang/may](https://github.com/Xudong-Huang/may) (Revision: `592a8cad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T12:08:54.167Z`  
> **Learning ID**: `learn-github-xudong-huang-may`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/queue_handoff.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f8fc6c09`: queue): fix lazy head-block init data race found by Miri. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/queue_handoff.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Working tree (uncommitted): full-Miri data-race fix for lazy head-block
initialization in `mpsc` (`legacy`/`ring`) and `spsc::Queue::peek`, clippy
cleanups (`spmc/ring.rs`, `mpmc_stress.rs`), backend doc wording,
`may_queue/CHANGES.md` `[Unreleased]` Fixed entry, and this handoff update;
other source matches `98ebb85`.
   backend gap vs origin no longer applies directly. Fresh Linux alternating
   rounds of `legacy` vs crossbeam controls were recorded in the 2026-12-28
   section below; Windows rounds (especially 1p1c) are still pending. The
   `ring` backend stays behind the `ring` feature; its measured rows remain in
   "mpsc performance". Keep `mpsc` `BLOCK_SHIFT` at 6. The small-batch
   `bulk_pop` adaptive delay for both mpsc backends is committed
   (`668277f`/`9f49cd1`/`d038ab0`, feature-gated in `98ebb85`).
   producer is ahead. Fresh Linux alternating rounds of legacy on master are
   recorded in the 2026-12-28 section below; Windows rounds are still worth
   recording.
   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed.
   Re-verified 2026-12-28: full Miri found a data race in `mpsc` (legacy and
   ring) and `spsc::Queue::peek` between the consumer
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Working tree (uncommitted): none; handoff updates since `d038ab0` are in
`816312d` and `98ebb85`.
   backend gap vs origin no longer applies directly. Run fresh alternating
   rounds of `legacy` vs crossbeam controls on Linux and Windows (especially
   Windows 1p1c) and record the numbers. The `ring` backend stays behind the
   `ring` feature; its measured rows remain in "mpsc performance". Keep `mpsc`
   `BLOCK_SHIFT` at 6. Working tree also carries the small-batch
   `bulk_pop` adaptive delay for both mpsc backends (see below).
   producer is ahead. Fresh multi-round benchmarks of legacy on master
   (Linux + Windows) are still worth recording.
   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed;
   `cargo +nightly miri test -p may_queue --lib` and
   `cargo +nightly miri test -p may_queue --test block_alloc_stack` pass
   (re-verify after `527ae5e`/`3216652`/`7d67f9b`). Ring wrap tests require
   `--features ring` and live at `mpsc::ring::tests::index_wrap` /
   `spmc::ring::tests::index_wrap` (verified on this checkout). The default
   legacy packed-pointer backends carry the accepted provenance/ABA caveat
   documented in their module docs.
6. **`mpsc_li
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f8fc6c09` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:08:54.165Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798546134165",
    "title": "fix lazy head-block init data race found by Miri",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Xudong-Huang/may",
    "source_uri": "https://github.com/Xudong-Huang/may",
    "source_version": "HEAD",
    "content_hash": "3c114ccbe11bf350da0cf69911f9801c5c6afe0c10f5d9c0fad3bb5fbdee2212"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:08:54.165Z"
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
  "auth_token": "adbbb85215b3cb7664a8b243393ed0947ec953afb70b0592d572135b3e1901c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
