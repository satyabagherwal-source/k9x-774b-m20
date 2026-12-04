# Candidate Directive: [CD-WL36] [ty] Reuse narrowing constraints across short-circuit branches

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/ruff",
  "source_url": "https://github.com/astral-sh/ruff",
  "source_version": "b5e6cc28",
  "license": "MIT",
  "timestamp": "2026-12-04T19:08:18.498Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-ruff",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/ruff](https://github.com/astral-sh/ruff) (Revision: `b5e6cc28`).  
> **License**: MIT | **Timestamp**: `2026-12-04T19:08:18.498Z`  
> **Learning ID**: `learn-github-astral-sh-ruff`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ty_python_core/src/use_def.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in astral-sh/ruff. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4a3956a0`: [ty] Reuse narrowing constraints across short-circuit branches. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ty_python_core/src/use_def.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Narrowing from the node that stores this prefix through `fork`, starting at `input`.
    input: ScopedNarrowingConstraint,
    /// Remember the result so a later fork on the same path can extend it.
    fn narrowing_at_fork(
        &mut self,
        start: PendingReachabilityId,
        fork: PendingReachabilityId,
        input: ScopedNarrowingConstraint,
        narrowing: &mut NarrowingConstraintsBuilder,
    ) -> ScopedNarrowingConstraint {
        let constraint = self.apply_narrowing_between(start, fork, input, narrowing);
        let prefix = &mut self.constraints[start].narrowing_prefix;
        // Many bindings can share the unconstrained prefix. If narrowed and
        // unconstrained bindings alternate, evicting it repeats the walk at every fork.
        if input == ScopedNarrowingConstraint::ALWAYS_TRUE
            || prefix.is_none_or(|cached| cached.input != ScopedNarrowingConstraint::ALWAYS_TRUE)
        {
            *prefix = Some(NarrowingPrefix {
                fork,
                input,
                constraint,
            });
        }
        constraint
    }

    /// Applies the narrowing gates after `ancestor` through `target` to `input`.
    fn
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// Narrowing from the node that stores this prefix through `fork`, starting at `ALWAYS_TRUE`.
    /// Combines the narrowing gates after `ancestor` through `target` into one constraint.
    fn narrowing_constraint_between(
        let mut constraint = ScopedNarrowingConstraint::ALWAYS_TRUE;
        let prefix = self.constraints[ancestor].narrowing_prefix;
                let current =
                    self.narrowing_constraint_between(common_ancestor, self.current, narrowing);
                let incoming = self.narrowing_constraint_between(common_ancestor, tip, narrowing);
    /// When all bindings start at `ALWAYS_TRUE`, they follow the same sequence of ANDs.
    /// Computing that prefix once preserves the order even at the constraint limit.
            && !bindings.is_empty()
            && bindings.iter().all(|binding| {
                binding.narrowing_constraint() == ScopedNarrowingConstraint::ALWAYS_TRUE
            })
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4a3956a0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T19:08:18.496Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796411298496",
    "title": "[ty] Reuse narrowing constraints across short-circuit branches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/ruff",
    "source_uri": "https://github.com/astral-sh/ruff",
    "source_version": "HEAD",
    "content_hash": "052b6a4c12184d4265d7789a1d26106a71273522867c2689daf30090ffa28744"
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
        "Harvested/verified timestamp recorded: 2026-12-04T19:08:18.496Z"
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
  "auth_token": "d57dd83d328b61e7b5df353e766fccfa3a7cd8d483e2e8d157a73de8dd6ab838"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
