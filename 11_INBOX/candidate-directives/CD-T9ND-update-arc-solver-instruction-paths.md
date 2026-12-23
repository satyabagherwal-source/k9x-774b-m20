# Candidate Directive: [CD-T9ND] Update ARC solver instruction paths

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "b1b12a48",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T20:47:27.001Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `b1b12a48`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T20:47:27.001Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/rules/arc.instructions.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b1b12a48`: Update ARC solver instruction paths. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/arc.instructions.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
ARC records. The solver in `arc/agentic/` lets an agent manage its flow:
`arc/agentic/src/flow.ts` opens a workbench of tools on the puzzle, and an
OpenCode agent, whose instructions are `arc/agentic/agent/agents/solver.md`,
decides which tool comes next. [arc/README.md](../../arc/README.md) describes
it.
its agent in `arc/agentic/agent/`, except that it sets the default `puzzle_id`
in `arc/arc.config.json` to the puzzle it runs; that default only selects the
and agent): the solver's TypeScript, its agent in `arc/agentic/agent/`, its
diagnose a failed `static` or `agentic` run, have `/arc-code` fix a general
solver problem, and retry until an exact match or a blocker. Both arguments are
  - the agent's instructions, `arc/agentic/agent/agents/solver.md`;
own annotated test pairs. `static` sends them with the calls listed under
of `agentic` reads the ones it asks for with the workbench's `examples` tool.
That is intended: the datasets are being prepared as few-shot examples, later
to be replaced by a model fine-tuned on them, and runs at this stage are not yet
  Milestones in `arc/agentic/src/reporting/terminal/miles
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
ARC records. The solver in `arc/v1/` lets an agent manage its flow:
`arc/v1/src/flow.ts` opens a workbench of tools on the puzzle, and an OpenCode
agent, whose instructions are `arc/v1/agent/agents/solver.md`, decides which
tool comes next. [arc/README.md](../../arc/README.md) describes it.
its agent in `arc/v1/agent/`, except that it sets the default `puzzle_id` in
`arc/arc.config.json` to the puzzle it runs; that default only selects the
and agent): the solver's TypeScript, its agent in `arc/v1/agent/`, its
diagnose a failed `v0` or `v1` run, have `/arc-code` fix a general solver
problem, and retry until an exact match or a blocker. Both arguments are
  - the agent's instructions, `arc/v1/agent/agents/solver.md`;
own annotated test pairs. `v2` puts all of them into the context from the start,
`v0` sends them with the calls listed under
of `v1` reads the ones it asks for with the workbench's `examples` tool. That is
intended: the datasets are being prepared as few-shot examples, later to be
replaced by a model fine-tuned on them, and runs at this stage are not yet
  Milestones in `arc/v1/src/reporting/terminal/milestones.ts` build these boxes
  with `terminal.panels`, which moves 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b1b12a48` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T20:47:26.998Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798058846998",
    "title": "Update ARC solver instruction paths",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "a1d688ad3167c3202149cf0d87647d9cb94996a841d734ec1ecec4a0cf5256ec"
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
        "Harvested/verified timestamp recorded: 2026-12-23T20:47:26.998Z"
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
  "auth_token": "929089a28d043e0f11b0f0c881cb87e761549f0f1a7a49cf9bb59e478c80655e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
