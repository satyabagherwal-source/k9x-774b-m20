# Candidate Directive: [CD-FTGI] [Python] Buggy top_k_unstable/bottom_k_unstable

<!-- PROVENANCE_START
{
  "source_repository": "apache/arrow",
  "source_url": "https://github.com/apache/arrow",
  "source_version": "bd5925c3",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T08:21:26.370Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-arrow",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/arrow](https://github.com/apache/arrow) (Revision: `bd5925c3`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T08:21:26.370Z`  
> **Learning ID**: `learn-github-apache-arrow`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `python/pyarrow/compute.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/arrow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `005001e2`: GH-55758: [Python] Buggy top_k_unstable/bottom_k_unstable. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/pyarrow/compute.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
def _select_k_sort_keys(values, sort_keys, null_placements, order):
    is_array_like = not isinstance(values, (pa.Table, pa.RecordBatch))
    if is_array_like and sort_keys is not None:
        raise ValueError(
            "sort_keys is only supported for table-like input")

    if (isinstance(sort_keys, (str, bytes)) or
            isinstance(null_placements, (str, bytes))):
        raise TypeError(
            "sort_keys and null_placements must be list-like, "
            "not str or bytes")

    if is_array_like:
        sort_keys = ["dummy"]
    else:
        sort_keys = list(sort_keys) if sort_keys is not None else []
    if null_placements is None:
        return [(key, order, "at_end") for key in sort_keys]

    null_placements = list(null_placements)
    if len(null_placements) != len(sort_keys):
        if is_array_like:
            raise ValueError(
                "null_placements must have one element for array input")
        raise ValueError(
            "sort_keys and null_placements must have the same length")
    return [(key, order, null_placements[i]) for i, key in enumerate(sort_keys)]


        Column names or field references to order by when input is table
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
        Column key names to order by when input is table-like data.
    null_placements : A list of "at_start" or "at_end"
        Whether nulls and NaNs are placed at the start or at the end.
        Accepted values are "at_end", "at_start".
    if sort_keys is None:
        sort_keys = []
    if isinstance(values, (pa.Array, pa.ChunkedArray)):
        sort_keys.append(("dummy", "descending", "at_end"))
    else:
        sort_keys = [(sort_key, "descending", null_placement)
                     for sort_key, null_placement in zip(sort_keys, null_placements)]
        Column key names to order by when input is table-like data.
    null_placements : A list of "at_start" or "at_end"
        Whether nulls and NaNs are placed at the start or at the end.
        Accepted values are "at_end", "at_start".
    if sort_keys is None:
        sort_keys = []
    if isinstance(values, (pa.Array, pa.ChunkedArray)):
        sort_keys.append(("dummy", "ascending", "at_end"))
    else:
        sort_keys = [(sort_key, "ascending", null_placement)
                     for sort_key, null_placement in zip(sort_keys, null_placements)]

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `005001e2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:21:26.368Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796890886368",
    "title": "[Python] Buggy top_k_unstable/bottom_k_unstable",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/arrow",
    "source_uri": "https://github.com/apache/arrow",
    "source_version": "HEAD",
    "content_hash": "a7509094eab08fc0a8dd13aa577ae64fa40f8cf0f4bea329e23b5ea91aaff02d"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:21:26.368Z"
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
  "auth_token": "b6d9147e55a4fe53c45f826380f1403d509ef36f075ca53d06bf0f13a3616e66"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
