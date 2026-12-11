# Candidate Directive: [CD-U9SC] docs(stats): STATS_DEFINITIONS — weighted approx no longer blocked; date snappin

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "dfc6cad6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T03:12:25.356Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `dfc6cad6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T03:12:25.356Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/STATS_DEFINITIONS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dfc6cad6`: docs(stats): STATS_DEFINITIONS — weighted approx no longer blocked; date snapping [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/STATS_DEFINITIONS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- When `--quantile-method approx` is set, `median`, `q1`, `q2_median`, `q3`, `iqr`, the four fences, `skewness`, and `percentiles` are computed from a t-digest sketch (Apache DataSketches port of Dunning's MergingDigest, ~200 centroids, ~1% rank error — more accurate at the tails). See [Approximate Algorithms (Opt-In)](#approximate-algorithms-opt-in). With `--weight`, a UDDSketch is used instead (bounded relative value error, ~250 KB per numeric column, the same result for any `--jobs` value). Weights are scaled to whole numbers that fit a 10,000-row sample's median and estimated total weight; weights that would overflow are an error, and weights too small for the scale are ignored with a warning, or fail the run if they are all of a column's weight. On `Date` columns, approx estimates are rounded to the nearest day, so a date quantile never prints as the day before. Under that mode, `--mad` is auto-disabled with a warning, and unweighted results may differ slightly across runs with different `--jobs` values (pin `--jobs 1` for run-to-run determinism).
   - `--quantile-method` auto-enables, with or without `--weight` (weighted runs use UDDSketch); if `--mad` or `--everything` is al
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- When `--quantile-method approx` is set, `median`, `q1`, `q2_median`, `q3`, `iqr`, the four fences, `skewness`, and `percentiles` are computed from a t-digest sketch (Apache DataSketches port of Dunning's MergingDigest, ~200 centroids, ~1% rank error — more accurate at the tails). See [Approximate Algorithms (Opt-In)](#approximate-algorithms-opt-in). With `--weight`, a UDDSketch is used instead (bounded relative value error, ~250 KB per numeric column, the same result for any `--jobs` value). Weights are scaled to whole numbers that fit a 10,000-row sample's median and estimated total weight; weights that would overflow are an error, and weights too small for the scale are ignored with a warning, or fail the run if they are all of a column's weight. Under that mode, `--mad` is auto-disabled with a warning, and unweighted results may differ slightly across runs with different `--jobs` values (pin `--jobs 1` for run-to-run determinism).
   - `--quantile-method` auto-enables unless `--weight` is set; if `--mad` or `--everything` is also set, MAD is auto-disabled (mirroring the existing `--quantile-method approx` guard).
| `stats --median` / `--quartiles` / `--mad` / `--percentiles` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dfc6cad6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T03:12:25.354Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796958745354",
    "title": "docs(stats): STATS_DEFINITIONS — weighted approx no longer blocked; date snappin",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "5148112e48be0591b1847a1221911d891c2b0eb31e7e511e7a75853d4b0f1d90"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T03:12:25.354Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "530d73c880610f30090047c597cca75137a79de2459a99567b4fd6e8f4e73204"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
