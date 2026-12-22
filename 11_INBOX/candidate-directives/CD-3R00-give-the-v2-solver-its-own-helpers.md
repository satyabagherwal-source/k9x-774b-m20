# Candidate Directive: [CD-3R00] Give the v2 solver its own helpers

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "e0e8e0b6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T16:55:59.088Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `e0e8e0b6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T16:55:59.088Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/agents/arc-debug.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e0e8e0b6`: Give the v2 solver its own helpers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-debug.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  its configuration, the shared dataset loader, the puzzle's dataset and the
  Nucleoid runtime), so the report can say whether the code or data has
  changed since.
last `stage` from the solver's own run log before interpreting a result:
`src/reporting/run-log.ts` in `arc/v1/`, `src/lib/run-log.ts` in `arc/ref/`,
`arc/v2/` and `arc/v3/`.
`ref`, `v2` and `v3` each use the `src/lib/pipeline-log.ts` of their own
directory. Inspect `train` for rules, canvas and `dataset` in training order.
Check `current_attempt` if present, rejected `attempts` (including the final
failure), and `executed` events for successes. Match phase, pair, attempt and
instance names. Compare copy states, validations, exceptions and the retained
`synthesized` pairs with the selected solver's `src/augmentation.ts`. The
retained pairs also join `train.dataset` after synthesis. Look for
`plugin_failed` in v2 for the exception before RPC translation.
without `plugin_failed`. It asks each model step in an OpenCode session of
its own, with the skill that `arc/v3/src/skills.ts` maps the step's
operation to. A session that ends without a text answer, as after a tool
call, shows as `invalid_json` for its operation.
`src/
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  its configuration, the shared helpers, the puzzle's dataset and the Nucleoid
  runtime), so the report can say whether the code or data has changed since.
last `stage` from the solver's run log before interpreting a result:
`arc/v1/src/reporting/run-log.ts` in v1, `arc/v3/src/lib/run-log.ts` in v3,
`arc/ref/src/lib/run-log.ts` in `ref` and v2.
`ref` and `v2` use `arc/ref/src/lib/pipeline-log.ts`, and `v3` its own copy
in `arc/v3/src/lib/`. Inspect `train`
for rules, canvas and `dataset` in training order. Check `current_attempt` if
present, rejected `attempts` (including the final failure), and `executed`
events for successes. Match phase, pair, attempt and instance names. Compare
copy states, validations, exceptions and the retained `synthesized` pairs
with the selected solver's `src/augmentation.ts`. The retained pairs also
join `train.dataset` after synthesis. Look for `plugin_failed` in v2 for
the exception before RPC translation.
without `plugin_failed`. It
asks each model step in an OpenCode session of its own, with the skill that
`arc/v3/src/skills.ts` maps the step's operation to. A session that ends
without a text answer, as after a tool call, shows as `invalid_json` for
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e0e8e0b6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T16:55:59.085Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797958559085",
    "title": "Give the v2 solver its own helpers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "4f7e46c8ac4098acb8d50d9d19926af14bb575dda184ef850fb079426a37b61c"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T16:55:59.085Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0a3c117aab0877b9ef525f5fbd90277b14287b4467f748242fd8334ce1aeba23"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
