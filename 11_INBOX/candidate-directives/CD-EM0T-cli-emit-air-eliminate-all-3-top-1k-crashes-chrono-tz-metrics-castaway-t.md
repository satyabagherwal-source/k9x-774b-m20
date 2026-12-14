# Candidate Directive: [CD-EM0T] cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & T

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T16:51:03.836Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T16:51:03.836Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/blaze-air/src/lower_stage_b.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca1859a1`: cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & Top-100 rustix/os_str_bytes exit-3. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-air/src/lower_stage_b.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                visit(next.0 as usize, true);
                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, next, unwind } => {
                        if next.is_some() {
                            if matches!(unwind, Unwind::Cleanup(_)) {
                                let row = view.places[dest.index()];
                                if row.parent.is_none() {
                                    let ssa = local_to_ssa[row.local.index()];
                                    if ssa != NO_SSA {
                                        resume_kill[b] = ssa;
                                    }
                                } else {
                                    mark_use_place(dest, use_bits.as_mut_slice());
                                }
                            } else {
                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                            }
                        } else if view.places[dest.index()].parent.is_some() {
                            mark_use_place(dest, use_bits.as_mut_slice());
                        }
                StmtKind::Intrinsic { callee, args, dest, next, un
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                visit(next.0 as usize, false);
                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, .. } => {
                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                StmtKind::Intrinsic { callee, args, dest, .. } => {
                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                StmtKind::InlineAsm { operands, outputs, next, .. } => {
                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca1859a1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T16:51:04.056Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797267064056",
    "title": "cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & T",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc-blaze-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea20f72d57bad654f660eb023279855933730668560a68e815409ecad5d57e81"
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
        "Harvested/verified timestamp recorded: 2026-12-14T16:51:04.057Z"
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
  "auth_token": "9ae0a0d3bd2f83b60dee3f301f5ba63a42d0ab79b8f904c036c86d39c84bde14"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
