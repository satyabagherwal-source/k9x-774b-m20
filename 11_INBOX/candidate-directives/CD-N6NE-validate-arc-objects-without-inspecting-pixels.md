# Candidate Directive: [CD-N6NE] Validate ARC objects without inspecting pixels

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "b0be220c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T15:03:27.338Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `b0be220c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T15:03:27.338Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/agents/arc-dataset.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0be220c`: Validate ARC objects without inspecting pixels. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-dataset.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Open `declarations` with one class-level validation `if`, without a kind
  guard. State an assumption of the transformation in terms of input
  dimensions, volume, descriptive properties, canvas bounds or relations
  between objects. Use `@first` for any property a rule changes. For example,
  a corner that gains one marker uses
  `if $Object.width * $Object.height is not $Object.volume@first + 1:` with
  `throw 'Corner {{$Object.id}} must leave exactly one space for its marker'`.
  Identify the object and the broken assumption, not its cells. Never read,
  construct, compare or print a pixel grid in `declarations`. Keep the
  cropped input grid in each constructor and state. The validation must
  also hold for correctly encoded copies moved one cell right and down
  and turned a quarter turn.
- No object of any pair breaks the validation rule. An object that breaks its
  assumption throws its message with its ID and no pixel data. Each pair's
  objects, moved one cell right and down, turned a quarter turn and encoded
  from their own cells, raise no error.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- The first rule after the class declaration is one validation rule, as in
  every dataset since 2-Dec-2026: a class-level `if` whose condition states
  how an object breaks the assumption that the rules make about it, and whose
  body throws a message that names the grid, such as
  `if any cell in $Object.grid.flat(): cell not in [0, $Object.color]:` with
  `throw 'Object grid {{$Object.grid}} contains a color other than {{$Object.color}}'`.
  Write the condition declaratively, with quantifiers, counting quantifiers,
  membership tests, list comparisons or comparisons of the standard entries,
  rather than a chain of calls that computes a count. Give it no kind guard,
  and read only input values: `grid`, a property that no rule changes, or the
  `@first` value of one that a rule changes. Choose an assumption the rules
  depend on, such as descriptive properties agreeing with the grid, a single
  cell, or the box that the rules move, that every object of every pair meets
  and that still holds when an object is moved one cell right and down and
  turned a quarter turn: the solver's agent may run the rules on such copies,
  with the workbench's `synthesize` tool, and a copy that br
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0be220c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T15:03:27.336Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797865407336",
    "title": "Validate ARC objects without inspecting pixels",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "7537d331709b90293a681a1f244705fe02b3608d4661010d7718b87a9c0fa8b9"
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
        "Harvested/verified timestamp recorded: 2026-12-21T15:03:27.336Z"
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
  "auth_token": "11ba4e041d8c22118f90778d3152fb57e661622ace0b2f968558a2fc828cd1b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
