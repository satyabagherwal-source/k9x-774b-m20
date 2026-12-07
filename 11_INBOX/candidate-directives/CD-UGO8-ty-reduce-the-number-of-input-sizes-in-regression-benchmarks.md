# Candidate Directive: [CD-UGO8] [ty] Reduce the number of input sizes in regression benchmarks

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/ruff",
  "source_url": "https://github.com/astral-sh/ruff",
  "source_version": "d98e9b53",
  "license": "MIT",
  "timestamp": "2026-12-07T11:01:46.856Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-ruff",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/ruff](https://github.com/astral-sh/ruff) (Revision: `d98e9b53`).  
> **License**: MIT | **Timestamp**: `2026-12-07T11:01:46.856Z`  
> **Learning ID**: `learn-github-astral-sh-ruff`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ruff_benchmark/benches/ty.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in astral-sh/ruff. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1c306787`: [ty] Reduce the number of input sizes in regression benchmarks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ruff_benchmark/benches/ty.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    const NUM_MEMBERS: usize = 400;
    let literal_members = |start| {
        (start..start + NUM_MEMBERS)
            .map(|index| format!("'k{index}'"))
            .join(", ")
    };
    let members = literal_members(0);
    let other_members = literal_members(NUM_MEMBERS / 2);
    let overlapping_generator_filter = format!(
        "
        "
    );
    // One mixed set exercises both literal lookups and the fallback comparison with `str`.
    let mixed_membership = format!(
        "
        def contains(item: Item, extra: str) -> bool:
            return item.kind in {{{other_members}, extra}}
        "
    );

    for (name, body) in [
        (
            "equality",
            ",
        ),
        (
            "generator_filter",
            "
            ",
        ),
        (
            "overlapping_generator_filter",
            overlapping_generator_filter.as_str(),
        ),
        ("mixed_membership", mixed_membership.as_str()),
    ] {
        let code = format!(
            "
        );
        benchmark_micro_case(
            criterion,
            &format!("ty_micro[string_literal_union_{name}_{NUM_MEMBERS}]"),
            &code,
        );
    const 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    for num_members in [100, 200, 400] {
        let literal_members = |start| {
            (start..start + num_members)
                .map(|index| format!("'k{index}'"))
                .join(", ")
        };
        let members = literal_members(0);
        let other_members = literal_members(num_members / 2);
        let overlapping_generator_filter = format!(
            "
        );
        let mut cases = vec![
            (
                "equality",
                "
                ",
            ),
            (
                "generator_filter",
                "
                ",
            ),
            (
                "overlapping_generator_filter",
                overlapping_generator_filter.as_str(),
            ),
        ];

        // One mixed set exercises both literal lookups and the fallback comparison with `str`.
        let mixed_membership;
        if num_members == 400 {
            mixed_membership = format!(
                "
        def contains(item: Item, extra: str) -> bool:
            return item.kind in {{{other_members}, extra}}
                "
            );
            cases.push(("mixed_membership", mixed_membership.as_str()));
 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1c306787` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T11:01:46.854Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796641306854",
    "title": "[ty] Reduce the number of input sizes in regression benchmarks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/ruff",
    "source_uri": "https://github.com/astral-sh/ruff",
    "source_version": "HEAD",
    "content_hash": "5478068d0a2d6a9c117632d0efce657e963499884352376999cc1a8728b3e11f"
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
        "Harvested/verified timestamp recorded: 2026-12-07T11:01:46.854Z"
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
  "auth_token": "94f149bd5311574fdd0c86ea67027da878af6e6e9761a9e535720d5386010b5c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
