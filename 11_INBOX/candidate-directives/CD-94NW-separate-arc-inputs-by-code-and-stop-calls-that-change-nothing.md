# Candidate Directive: [CD-94NW] Separate ARC inputs by code and stop calls that change nothing

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "e6929364",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T12:16:53.468Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `e6929364`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T12:16:53.468Z`  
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
Prevents defects observed in production commit `e6929364`: Separate ARC inputs by code and stop calls that change nothing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-debug.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
   same call too often, refused each time or carried out without a change. Logs
   from before 20-Dec-2026 have one `session` instead. `few_shot` has the
   settings `scope` and `delivery`, and `examples`, the IDs of the datasets the
   model had in its context from the start. With the delivery `tool` that list
   is empty, and `calls` shows which examples the agent asked for. Logs from
   before 19-Dec-2026 have no `few_shot`; their agents had the tool.
   that the same call had come to the same end before: the same refusal with
   the work as it stood, or carried out with the work left exactly as it was. A
   call that only reads (`puzzle`, `examples`, `grammar`, `components`,
   `status`) is marked only when it is refused. A `puzzle` result holds the
   run's `separation` and each input's `input_components`, the connected
   components that the workbench separated by code before the agent started,
   unless `workbench.separation` was `null`. Older logs have no
   `input_components` and mark only refusals. `checks` lists what did not agree
   with the puzzle at that point, and `remaining` the operations with work
   left. The log has neither what the agent wrote besides its calls
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
   same refused call too often. Logs from before 20-Dec-2026 have one `session`
   instead. `few_shot` has the settings `scope` and `delivery`, and `examples`,
   the IDs of the datasets the model had in its context from the start. With
   the delivery `tool` that list is empty, and `calls` shows which examples the
   agent asked for. Logs from before 19-Dec-2026 have no `few_shot`; their
   agents had the tool.
   that the same call had met the same refusal before, with the work as it
   stood. `checks` lists what did not agree with the puzzle at that point, and
   `remaining` the operations with work left. The log has neither what the
   agent wrote besides its calls nor calls OpenCode itself turned down, such as
   one to an unknown tool; only the terminal showed those.
  it had the tool, and whether they relate to the puzzle; every refusal and its
  cause; refused calls repeated unchanged; how often it replaced the world
  model, and why; and whether the last `define` or `instances` was followed by
  `execute` and, for test objects, by new drawings. Explain more than one turn,
  an `outcome.error`, and every check that was open at an overridden
  submission. Explain more than o
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6929364` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T12:16:53.466Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797769013466",
    "title": "Separate ARC inputs by code and stop calls that change nothing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "c47c02c02ffbec4ef7c7f63d196f9ff8743be734f6c255efd210be0f2bb47af1"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T12:16:53.466Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a4ef6f6cd00ed54fae6daa8fc378725c2c6e014d4b5bc86113cb3b49f7fbe777"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
