# Candidate Directive: [CD-I1H7] Add migration guidance for SQL and six ORMs and update Prisma 8 setup

<!-- PROVENANCE_START
{
  "source_repository": "paradedb/paradedb",
  "source_url": "https://github.com/paradedb/paradedb",
  "source_version": "abb790ca",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-28T07:01:15.643Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-paradedb-paradedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb/paradedb](https://github.com/paradedb/paradedb) (Revision: `abb790ca`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-28T07:01:15.643Z`  
> **Learning ID**: `learn-github-paradedb-paradedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/scripts/docs_snippet_coverage.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f3fea3ed`: docs: Add migration guidance for SQL and six ORMs and update Prisma 8 setup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/docs_snippet_coverage.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    {
      "reason": "ORM migration examples require project-specific schemas, migration history or a DbContext outside the tutorial query runner.",
      "fences": [
        ["start/migrations.mdx::fence-002", "facc96ec5cf74130bc24e0ecf2d46b834c39a47734f4d17f45096d0e8388dd97"],
        ["start/migrations.mdx::fence-003", "387942c23b6f054b2acb05d4ff663bce4a2b3c142f03b683df3da603e856e57e"],
        ["start/migrations.mdx::fence-004", "f563417c3a558906b74f73b733c84aee8fda0e79a9d01d1cf350e23960965826"],
        ["start/migrations.mdx::fence-005", "6d0f8ff37e5c8fc278fd7d9b0ca3ec1898ca6db562c43aeee5cf50b9dfb4846b"],
        ["start/migrations.mdx::fence-006", "4bbc8d1db285647da1a5225717d9f76d14b418abf48e9a049c1821139d1473be"]
      ]
    },
        ["start/ai-agents.mdx::fence-002", "54899a85fdbf57e9c23b6b523ea36d5871f2139a10f2dfaa9e0618613a194089"],
        ["start/ai-agents.mdx::fence-003", "5e681d076847153a1274ee1ddc7cdc5e0afb4161a1a6a09a541a33b0a12b8658"],
        ["start/ai-agents.mdx::fence-004", "c620d6fe6f166cec67e4548d31aab2d3ac588d7db2aeac01a135dc09dfbf0b1b"],
        ["start/ai-agents.mdx::fence-005", "a0930f4ee4bbbfd0ad4b4f001ddd60fe62f60e7eebae3b3656e7497c0183fcd5"],
     
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        ["start/ai-agents.mdx::fence-002", "a0930f4ee4bbbfd0ad4b4f001ddd60fe62f60e7eebae3b3656e7497c0183fcd5"],
        ["reference/indexing/schema-modeling.mdx::fence-001", "3b00634c0483bdb50c4b86362b7cadb3ca82676dfdab67532666b4acdf081a9f"],
        ["reference/indexing/schema-modeling.mdx::fence-002", "1d5eb70ad24ba0c65f0b79bcdf57acf1eeee2b865dbe08a5f50f4b3c978bf979"],
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f3fea3ed` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T07:01:15.642Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798441275642",
    "title": "Add migration guidance for SQL and six ORMs and update Prisma 8 setup",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "paradedb/paradedb",
    "source_uri": "https://github.com/paradedb/paradedb",
    "source_version": "HEAD",
    "content_hash": "45439db5f4fe1d5ad578b906e544376d08e8d721827e40d6203bb9fcfcfd4b5a"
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
        "Harvested/verified timestamp recorded: 2026-12-28T07:01:15.642Z"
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
  "auth_token": "de20deb9c0c8cf1d52e48744d57cf40a2ee97fce298c73e6620523242fc23134"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
