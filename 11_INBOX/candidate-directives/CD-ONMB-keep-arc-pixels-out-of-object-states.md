# Candidate Directive: [CD-ONMB] Keep ARC pixels out of object states

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "c7efa957",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T11:36:19.091Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `c7efa957`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T11:36:19.091Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/agents/arc-dataset.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c7efa957`: Keep ARC pixels out of object states. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-dataset.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  `Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, ...)`;
  Each class takes the optional `kind: str = 'default'` first, then
  starting with `this.kind is kind`. Every implementation passes the kind as
  a bare word, such as `kind=l9100`, or `kind=unknown` for a shape that the
  pairs never show, so no instance takes the default. The default keeps its
  quotes because accepted Nucleoid takes only a literal as a parameter default.
  Add only the descriptive properties the transformation needs, such as
  categorical colors or coordinates of points and holes. Keep pixel data in
  the pair matrices and full-canvas instance masks. Never pass or store a
  `grid` or a copy of the pixel matrix under another name.
  construct, compare or print a pixel grid in `declarations`. The validation
  must also hold for correctly encoded copies moved one cell right and down
  `<instance_name> is <Class>(kind=<kind>, x=<x>, y=<y>, width=<width>, height=<height>, orientation=<orientation>, volume=<volume>, ...)`,
  arguments matching its parameters. `width` and `height` measure the input
  mask's nonzero bounding box and `volume` counts its nonzero
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  `Object(grid: list, kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, ...)`;
  Each class whose instances are annotated objects takes `grid: list` first,
  the object's input cells: its input mask cropped to its nonzero bounding box,
  as `crop` in `arc/v1/src/domain/matrix.ts` crops it, a list of rows with each
  cell's color and `0` where the box holds no cell of the object, so it has
  `height` rows, `width` columns and `volume` nonzero cells. It then takes the
  optional `kind: str = 'default'`, which names no geometry, then the standard
  entries
  starting with `this.grid is grid` and `this.kind is kind`. Every
  implementation passes its object's grid first, as a list literal such as
  `grid=[[0, 4, 0], [4, 4, 4]]` or `grid=[[2]]`, and its kind second, as a
  bare word, such as `kind=l9100`, or `kind=unknown` for an object of a shape
  that the pairs never show, so no instance takes the default. No rule assigns
  `grid`, so every output state keeps its object's input grid; the crop lives
  only in the implementation and the states, and the instance masks keep
  their full canvas. The default keeps its quotes, because accepted Nu
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c7efa957` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:36:19.089Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797939379089",
    "title": "Keep ARC pixels out of object states",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "2b434243b18b2d03bec6265e70863a833aeeaa9c41a3635eb85dd317cfc48790"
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:36:19.089Z"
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
  "auth_token": "b17fd1d2a9c4523aae6302acfc5fb3ff48e6237c89a66ea9d11fc1e577224aa3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
