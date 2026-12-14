# Candidate Directive: [CD-E8W9] cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & T

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "c7335c71",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T16:50:47.049Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `c7335c71`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T16:50:47.049Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-14T16:50:47.046Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797267047046",
    "title": "cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & T",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "ea20f72d57bad654f660eb023279855933730668560a68e815409ecad5d57e81"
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
        "Harvested/verified timestamp recorded: 2026-12-14T16:50:47.046Z"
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
  "auth_token": "bc24d2dd8cfd641423a9248b15ea44c065443091bfc74978282028d35a032502"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
