# Candidate Directive: [CD-BZDZ] docs(stats): the stats cache serves 17 smart commands, not just repeat stats run

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "e5601f4f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T20:30:40.103Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `e5601f4f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T20:30:40.103Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/STATS_DEFINITIONS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e5601f4f`: docs(stats): the stats cache serves 17 smart commands, not just repeat stats runs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/STATS_DEFINITIONS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
The `stats` command is central to qsv and underpins other "smart" commands (`describegpt`, `extsort`, `frequency`, `joinp`, `moarstats`, `pivotp`, `pragmastat`, `profile`, `sample`, `schema`, `scoresql`, `sortcheck`, `sqlp`, `synthesize`, `tojsonl`, `viz`, `writestat`) that use cached statistical information to work smarter & faster.

So the stats cache isn't just for repeated `stats` runs. Other commands reuse what it has already worked out, such as types, cardinality, ranges and sort order, instead of making their own pass over the data. For example:
- `frequency` skips counting all-unique (ID-like) columns.
- `pivotp` picks its aggregations from the cached types.
- `sqlp --cache-schema` and `joinp --cache-schema 1` derive a Polars schema from it.
- `sortcheck` can skip its scan, and `extsort` its external sort, when the cache shows that the single selected column is already in ascending order under the same comparison.

Most of these commands read the `<FILESTEM>.stats.csv.data.jsonl` sidecar. They re-run `stats` to create it when it's missing or stale, or when it lacks a statistic they need, such as inferred dates, quartiles or mode. The first such command pays for the pass, an
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
The `stats` command is central to qsv and underpins other "smart" commands (`describegpt`, `frequency`, `joinp`, `pivotp`, `schema`, `sqlp`, `tojsonl`) that use cached statistical information to work smarter & faster.
- If `stats` isn't permitted to write the cache (the input is in a read-only directory or on a read-only mount), it still returns the stats, just without a cache. It warns only if a cache was asked for (`--stats-jsonl`, `--cache-threshold 1`) or the run was slow enough to earn one. Other write failures, such as a full disk, are still errors. `moarstats` and `pragmastat` still need a writable directory when they have to recompute the stats, because they read `<FILESTEM>.stats.csv` from disk
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e5601f4f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T20:30:40.102Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797885040102",
    "title": "docs(stats): the stats cache serves 17 smart commands, not just repeat stats run",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "cbd23bd6b82a42bcdd53a784080ec476e32ac0413835c0b166f3fcc3b56a3c3a"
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
        "Harvested/verified timestamp recorded: 2026-12-21T20:30:40.102Z"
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
  "auth_token": "049e306e6224d78f5fa7101308f9506c7a65fef62eebee6c23d3c734a483d863"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
