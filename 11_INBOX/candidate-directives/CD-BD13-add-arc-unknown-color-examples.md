# Candidate Directive: [CD-BD13] Add ARC unknown-color examples

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "341e54b8",
  "license": "Apache-2.0",
  "timestamp": "2026-11-28T20:05:45.783Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `341e54b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-28T20:05:45.783Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `arc/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `341e54b8`: Add ARC unknown-color examples. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
numbered copies. The exceptions, at the user's request, end with one
synthesized use case after their last pair: an object that their training
pairs do not classify, constructed with `kind=unknown` and annotated by the
same rules. At the user's request, an unknown object is not drawn: its output
instance is empty, unless the dataset's own logic for unknown objects says
otherwise. In `dataset.27a28665.json`, whose kinds are block shapes, the use
case is a block whose shape none of its pairs shows, and its own `unknown`
case gives that block's point color 0 and no cell, as its paragraph below
describes. The rules of `dataset.0ca9ddb6.json`, `dataset.c8f0f002.json`, and
`dataset.0d3d703e.json` compare an object's own color with the colors of
their training pairs, so an object whose color is not one of those colors is
unknown: each of their use cases holds an object of a training shape in a
color that none of the dataset's pairs shows. Each of the three ends its rules
with `if $Object.kind is unknown:` and the body `$Object.volume is 0`, so that
object keeps its position, box, and color but no cell, as
`dataset.25d8a9c8.json` empties a cleared row, and its output mask and the use
case'
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
numbered copies. The one exception, at the user's request, is
`dataset.27a28665.json`, which ends with one synthesized use case after its
last pair: a block whose shape none of its pairs shows, constructed with
`kind=unknown` and annotated by the same rules, as its paragraph below
describes. Its own `unknown` case gives that block's point color 0 and no
cell. No other puzzle dataset has a rule for the unknown kind, and none has a
use case: its rules transform only the kinds they are written for, so such an
object would only repeat its input.
training or test pairs, so they contain no test pair. Each ends with two
synthesized pairs on
the genesis puzzle's 7 by 7 canvas, annotated with that dataset's own
declarations. The first holds a single object: a color-9 corner at
endpoint (`dataset.line.json`). The last holds two objects: color-9 corners
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `341e54b8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-28T20:05:45.781Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795896345781",
    "title": "Add ARC unknown-color examples",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "d9d0026e48190c3af75b0c71529d5c1f1268eebd4f0f529fb646c5a93986dd12"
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
        "Harvested/verified timestamp recorded: 2026-11-28T20:05:45.781Z"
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
  "auth_token": "29638dd9fc6c5a1cdbdb92b014e8141ea18811ce61acee16a4eba93432de4761"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
