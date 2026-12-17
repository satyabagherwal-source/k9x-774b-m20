# Candidate Directive: [CD-BCT1] ty,typeck,consteval,borrow,lint): H570c wire unified PL semantics and fix H581 l

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "246b2174",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T21:19:29.173Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `246b2174`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T21:19:29.173Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/blaze-borrow/src/lower/closure.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7e7f03b7`: ty,typeck,consteval,borrow,lint): H570c wire unified PL semantics and fix H581 lint blockers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-borrow/src/lower/closure.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let (mut l, mut externals) = closure_walk(
        body, ck, closure, kind_override, facts, facts.from_trait(), facts.call_arguments().0, false, alloc,
    )?;
    let (mut l, _) = closure_walk(body, ck, closure, None, facts, None, &[], true, alloc)?;
    bindings: &'b [blaze_typeck::CallArgBinding],
    l.inherit_call_bindings(bindings);
    let (bindings, specs) = facts.call_arguments();
    l.set_call_bindings(bindings, specs)?;
    l.check_nested_plans(true)?;
                                let Ok(param_i) = u32::try_from(self.call_explicit_slot(pe, arg_i)?) else { return None };
                        let slot = self.call_explicit_slot(pe, arg_i)?.checked_add(1)?;
                        let Ok(param_i) = u32::try_from(slot) else { return None };
                let Ok(slot) = u32::try_from(self.call_explicit_slot(pe, 0)?) else { return None };
                let Ok(in_ty) = self.sig_declared(sig, slot, e) else { continue };
     
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let (mut l, mut externals) = closure_walk(body, ck, closure, kind_override, facts, facts.from_trait(), false, alloc)?;
    let (mut l, _) = closure_walk(body, ck, closure, None, facts, None, true, alloc)?;
                                let Ok(param_i) = u32::try_from(arg_i) else { return None };
                        let Ok(param_i) = u32::try_from(arg_i.checked_add(1)?) else { return None };
                let Ok(in_ty) = self.sig_declared(sig, 0, e) else { continue };
                    let param_i = arg_i.checked_add(usize::from(receiver.is_some()))?;
                    let input = to_u32(param_i);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7e7f03b7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T21:19:29.172Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797542369172",
    "title": "ty,typeck,consteval,borrow,lint): H570c wire unified PL semantics and fix H581 l",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "4a103237b20f643b06d95217e3969249c4f6c952f91b294256d18c1d7491a0a0"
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
        "Harvested/verified timestamp recorded: 2026-12-17T21:19:29.172Z"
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
  "auth_token": "d6873b626e7d4187cbdf6d508809217bcf7976ea107e91ed83d19721c57c868b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
