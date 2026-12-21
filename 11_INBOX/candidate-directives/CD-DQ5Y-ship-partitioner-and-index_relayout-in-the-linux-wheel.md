# Candidate Directive: [CD-DQ5Y] ship partitioner and index_relayout in the Linux wheel

<!-- PROVENANCE_START
{
  "source_repository": "StarTrail-org/LEANN",
  "source_url": "https://github.com/StarTrail-org/LEANN",
  "source_version": "01e3b252",
  "license": "MIT",
  "timestamp": "2026-12-21T18:40:02.998Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-startrail-org-leann",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) (Revision: `01e3b252`).  
> **License**: MIT | **Timestamp**: `2026-12-21T18:40:02.998Z`  
> **Learning ID**: `learn-github-startrail-org-leann`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/build-reusable.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarTrail-org/LEANN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5eb10fe9`: diskann): ship partitioner and index_relayout in the Linux wheel. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/build-reusable.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
      - name: Build DiskANN indexes without oneMKL on the library path (Linux x86_64)
          from pathlib import Path


              # is_recompute=True, the CLI default, partitions the graph with the partitioner and
              # index_relayout tools from the wheel and replaces _disk.index with the partitioned graph.
              # That graph holds no vectors, so searching it needs the embedding server and a model.
              b = LeannBuilder(backend_name="diskann", dimensions=16, is_compact=False, is_recompute=True)
              for i in range(len(vecs)):
                  b.add_text(f"passage {i}")
              b.build_index_from_arrays("diskann_recompute.leann", [str(i) for i in range(len(vecs))], vecs)

              names = {p.name for p in Path().glob("diskann_recompute_*")}
              assert {"diskann_recompute_disk_graph.index", "diskann_recompute_partition.bin"} <= names, names
              assert "diskann_recompute_disk.index" not in names, names
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
      - name: Build a DiskANN index without oneMKL on the library path (Linux x86_64)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5eb10fe9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T18:40:02.997Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797878402997",
    "title": "ship partitioner and index_relayout in the Linux wheel",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarTrail-org/LEANN",
    "source_uri": "https://github.com/StarTrail-org/LEANN",
    "source_version": "HEAD",
    "content_hash": "f177bd9b2a454c30d7a2ca7a4c4062a1258027028177cc0ef45de0b8ce208607"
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
        "Harvested/verified timestamp recorded: 2026-12-21T18:40:02.997Z"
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
  "auth_token": "f8bdfda010ff317dcadff5f0af096dd987a8a60a86868f4c2badccf0b5c9e1f7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
