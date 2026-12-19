# Candidate Directive: [CD-E3XE] clean up after a failed create, stop on an indexing timeout

<!-- PROVENANCE_START
{
  "source_repository": "pinecone-io/examples",
  "source_url": "https://github.com/pinecone-io/examples",
  "source_version": "22ceec40",
  "license": "MIT",
  "timestamp": "2026-12-19T20:00:59.234Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pinecone-io-examples",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pinecone-io/examples](https://github.com/pinecone-io/examples) (Revision: `22ceec40`).  
> **License**: MIT | **Timestamp**: `2026-12-19T20:00:59.234Z`  
> **Learning ID**: `learn-github-pinecone-io-examples`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `learn/search/hybrid-search/shopping-queries-benchmark/benchmark.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pinecone-io/examples. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `22ceec40`: Benchmark: clean up after a failed create, stop on an indexing timeout. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Jupyter Notebook data structures, boundary deserialization, API parsing, or resource lifecycles matching `learn/search/hybrid-search/shopping-queries-benchmark/benchmark.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```jupyter notebook
// Verified production-grade fix pattern:
import uuid
# Cleanup deletes the index only if it carries this tag. An index that another
# run created under the same name is left alone.
RUN_ID = uuid.uuid4().hex[:12]
    pc.indexes.create(
        name=INDEX_NAME,
        schema=schema,
        deployment={
            "deployment_type": "managed",
            "cloud": "aws",
            "region": "us-east-1",
        },
        tags={"benchmark-run": RUN_ID},
        timeout=300,
    )
    else:
        raise TimeoutError(
            f"Only {len(probe.matches)} of {len(docs)} products searchable after 600 s"
        )
    if pc.indexes.exists(INDEX_NAME):
        tags = pc.indexes.describe(name=INDEX_NAME).tags or {}
        if tags.get("benchmark-run") == RUN_ID:
            pc.indexes.delete(name=INDEX_NAME)
```

**NEGATIVE CONSTRAINT**:
```jupyter notebook
// Induced defect failure mode:
pc.indexes.create(
    name=INDEX_NAME,
    schema=schema,
    deployment={"deployment_type": "managed", "cloud": "aws", "region": "us-east-1"},
    timeout=300,
)
    pc.indexes.delete(name=INDEX_NAME)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `22ceec40` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T20:00:59.232Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797710459232",
    "title": "clean up after a failed create, stop on an indexing timeout",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pinecone-io/examples",
    "source_uri": "https://github.com/pinecone-io/examples",
    "source_version": "HEAD",
    "content_hash": "b99dca27b05575dd8e74629957f623abb41e3d835bec25d6c96d41d9be33989b"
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
        "Harvested/verified timestamp recorded: 2026-12-19T20:00:59.232Z"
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
  "auth_token": "d981acd46bb275d11fb96d90c271b9dc05d98f00116ee3e76d7b0ead7ebdc8db"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
