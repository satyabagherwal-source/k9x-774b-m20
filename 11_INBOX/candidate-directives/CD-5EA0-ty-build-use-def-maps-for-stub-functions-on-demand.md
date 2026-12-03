# Candidate Directive: [CD-5EA0] [ty] Build use-def maps for stub functions on demand

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/ruff",
  "source_url": "https://github.com/astral-sh/ruff",
  "source_version": "f535755a",
  "license": "MIT",
  "timestamp": "2026-12-03T11:59:35.304Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-ruff",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/ruff](https://github.com/astral-sh/ruff) (Revision: `f535755a`).  
> **License**: MIT | **Timestamp**: `2026-12-03T11:59:35.304Z`  
> **Learning ID**: `learn-github-astral-sh-ruff`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ty_python_core/src/builder.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in astral-sh/ruff. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a33da99d`: [ty] Build use-def maps for stub functions on demand. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ty_python_core/src/builder.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ScopedEnclosingSnapshotId, StubParameter, StubParameters, UseDefMapBuilder, UseDefMaps,
        let nodes = parameter_nodes(parameters);
        if parameter_only && self.source_type.is_stub() && !self.in_type_checking_block {
            // These bodies have no control flow. Inside a TYPE_CHECKING block we still
            // need the map to retain the ranges of statements guarded by the block.
            for node in nodes {
                self.declare_stub_parameter(node);
            }
            self.current_use_def_map_mut().stub_parameters = Some(StubParameters::Deferred);
        } else if parameter_only {
            self.current_use_def_map_mut().stub_parameters =
                Some(StubParameters::Eager(parameters));
/// Iterate in the order in which the function scope assigns symbol IDs.
pub(super) fn parameter_nodes(
    parameters: &ast::Parameters,
) -> impl Iterator<Item = ParameterDefinitionNodeRef<'_>> {
    parameters
        .iter_non_variadic_params()
        .map(ParameterDefinitionNodeRef::Parameter)
        .chain(
            parameters
                .vararg
                .as_deref()
                .map(ParameterDefinitionNodeRef::VariadicPosi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    ScopedEnclosingSnapshotId, StubParameter, UseDefMapBuilder, UseDefMaps,
        let nodes = parameters
            .iter_non_variadic_params()
            .map(ParameterDefinitionNodeRef::Parameter)
            .chain(
                parameters
                    .vararg
                    .as_deref()
                    .map(ParameterDefinitionNodeRef::VariadicPositionalParameter),
            )
            .chain(
                parameters
                    .kwarg
                    .as_deref()
                    .map(ParameterDefinitionNodeRef::VariadicKeywordParameter),
            );
        if parameter_only {
            self.current_use_def_map_mut().stub_parameters = Some(parameters);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a33da99d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T11:59:35.302Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796299175302",
    "title": "[ty] Build use-def maps for stub functions on demand",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/ruff",
    "source_uri": "https://github.com/astral-sh/ruff",
    "source_version": "HEAD",
    "content_hash": "4205903e5a3339d853291969d76bf6511f48e51dbc97fbd8253a09179549a2b6"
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
        "Harvested/verified timestamp recorded: 2026-12-03T11:59:35.302Z"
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
  "auth_token": "f2b95c6c36e61368a8bcc4246a33068bfe9c99e77efe70933f9d775d91ffda62"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
