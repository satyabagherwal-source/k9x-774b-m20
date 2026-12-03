# Candidate Directive: [CD-32S5] [MOD-16587] Add GEO fields to the MS MARCO dataset generator

<!-- PROVENANCE_START
{
  "source_repository": "RediSearch/RediSearch",
  "source_url": "https://github.com/RediSearch/RediSearch",
  "source_version": "c9080214",
  "license": "NOASSERTION",
  "timestamp": "2026-12-03T00:17:56.693Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-redisearch-redisearch",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [RediSearch/RediSearch](https://github.com/RediSearch/RediSearch) (Revision: `c9080214`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-03T00:17:56.693Z`  
> **Learning ID**: `learn-github-redisearch-redisearch`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/benchmarks/scripts/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c9080214`: [MOD-16587] Add GEO fields to the MS MARCO dataset generator. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/benchmarks/scripts/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# 2. Generate dataset (50% sample → 5,978,761 docs). --doc-limit is required:
#    the default of 5,000,000 stops short of the full sample.
  --doc-limit 6000000 \
# Or skip the download and extraction: stream the tar (`--tar-path -`), so
# only the output needs disk space (~60 GB per format)
curl -s https://msmarco.z22.web.core.windows.net/msmarcoranking/msmarco_v2_doc.tar \
  | python3 generate_msmarco_dataset.py \
      --tar-path - \
      --sample-pct 50 \
      --doc-limit 6000000 \
      --dataset-name 6M-msmarco-documents \
      --output-dir ./output

  g_uniform GEO
  g_cluster GEO
> **Note**: the same holds for the GEO fields (`generate_geo_fields_for_doc`)
> and the `QUERY_geo*.csv` workloads. Each run also writes
> `<dataset-name>.query_match_counts.md`: every GEO query's match count over
> all docs and over one benchmark load, checked against its group's size band.

  n_uniform NUMERIC n_uniform_small NUMERIC n_cat NUMERIC doc_len NUMERIC \
  g_uniform GEO g_cluster GEO
  n_uniform NUMERIC n_uniform_small NUMERIC n_cat NUMERIC doc_len NUMERIC \
  g_uniform GEO g_cluster GEO
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# 2. Generate dataset (50% sample → ~6M docs)
  n_uniform NUMERIC n_uniform_small NUMERIC n_cat NUMERIC doc_len NUMERIC
  n_uniform NUMERIC n_uniform_small NUMERIC n_cat NUMERIC doc_len NUMERIC
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c9080214` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T00:17:56.691Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796257076691",
    "title": "[MOD-16587] Add GEO fields to the MS MARCO dataset generator",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "RediSearch/RediSearch",
    "source_uri": "https://github.com/RediSearch/RediSearch",
    "source_version": "HEAD",
    "content_hash": "56e2d1b80066beb69abd850d6d17c6fad213d3489b56887af08237a9a1d7a6f7"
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
        "Harvested/verified timestamp recorded: 2026-12-03T00:17:56.691Z"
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
  "auth_token": "a082b32576e44fd9abd5345b1034a0b71fc4c240a100a7715e6880ea5a925f1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
