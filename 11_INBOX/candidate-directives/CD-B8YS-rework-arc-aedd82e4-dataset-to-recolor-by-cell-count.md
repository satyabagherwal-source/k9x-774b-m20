# Candidate Directive: [CD-B8YS] Rework ARC aedd82e4 dataset to recolor by cell count

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "862e82f7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T09:09:15.940Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `862e82f7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T09:09:15.940Z`  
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
Prevents defects observed in production commit `862e82f7`: Rework ARC aedd82e4 dataset to recolor by cell count. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
total (2, 3, 3, and 3 per training pair and 5 in the test pair). Every input and
output retains its original canvas, colors, positions, and zero cells: 3 by 3, 4
by 4, 5 by 4, and 3 by 3 in the training pairs and 5 by 4 in the test pair, rows
by columns. Each input shows a few color-2 figures on a background of zero
cells, and its output leaves the whole scene in place and recolors only the lone
cells: every figure of a single cell turns color 1, 6 of the 11 training
figures, while every larger figure keeps color 2. Each object is one whole
figure, the unit seen first, whose cells touch through edges, listed in reading
order of each figure's first cell: a 2 by 2 block and a single cell in the first
training pair; a T of four cells and two single cells in the second; a C of five
cells, a single cell, and a row of three cells in the third; and a corner of
three cells and two single cells in the fourth. Cells that touch only at a
corner belong to separate figures, which the first and fourth training pairs
settle: each of their single cells touches another figure at a corner, so
joining cells across corners would make either input one figure of five cells,
with no single cell left to t
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
total (2, 3, 3, and 3 per training pair and 5 in the test pair). Every input
and output retains its original canvas, colors, positions, and zero cells: 3 by
3, 4 by 4, 5 by 4, and 3 by 3 in the training pairs and 5 by 4 in the test
pair, rows by columns. Each input shows a few color-2 figures on a background
of zero cells, and its output leaves the whole scene in place and recolors only
the lone cells: every figure of a single cell turns color 1, 6 of the 11
training figures, while every larger figure keeps color 2. Each object is one
whole figure, the unit seen first, whose cells touch through edges, listed in
reading order of each figure's first cell: a 2 by 2 block and a point in the
first training pair; a T of four cells and two points in the second; a C of
five cells, a point, and a row of three cells in the third; and a corner of
three cells and two points in the fourth. Cells that touch only at a corner
belong to separate figures, which the first and fourth training pairs settle:
each of their points touches another figure at a corner, so joining cells
across corners would make either input one figure of five cells, with no point
left to turn. The single cell decides, not th
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `862e82f7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T09:09:15.938Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798103355938",
    "title": "Rework ARC aedd82e4 dataset to recolor by cell count",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "afb88a707d81e930b48f2fb07b533f6f2ad3301df7168651fb217d3b3b19d3ce"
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
        "Harvested/verified timestamp recorded: 2026-12-24T09:09:15.938Z"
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
  "auth_token": "dc42ed8e7b8b9faf06bbdcae093046c32b98715429ee9a882dfab9afda89b9c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
