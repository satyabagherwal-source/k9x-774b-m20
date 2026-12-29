# Candidate Directive: [CD-XSMJ] queue): fix lazy head-block init data race found by Miri

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T12:09:06.623Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T12:09:06.623Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:09:06.854Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798546146853",
    "title": "queue): fix lazy head-block init data race found by Miri",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xudong-huang-may-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5e554022ed97a07ca81d2b37a31983b8f474ff1faf452db9c9fd30992809ccd9"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:09:06.854Z"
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
  "auth_token": "fe970735963deb151a0fcd917079e18286b5a98153ce33be3bfceaebf107ea3f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
