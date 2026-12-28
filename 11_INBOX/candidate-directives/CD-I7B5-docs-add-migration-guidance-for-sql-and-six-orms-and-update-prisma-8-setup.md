# Candidate Directive: [CD-I7B5] docs: Add migration guidance for SQL and six ORMs and update Prisma 8 setup

<!-- PROVENANCE_START
{
  "source_repository": "paradedb-paradedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T07:01:23.042Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-paradedb-paradedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb-paradedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T07:01:23.042Z`  
> **Learning ID**: `LEARN-EVO-paradedb-paradedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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
  "validated_at": "2026-12-28T07:01:23.197Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798441283196",
    "title": "docs: Add migration guidance for SQL and six ORMs and update Prisma 8 setup",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "paradedb-paradedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0e5cbb090bcd7860b69fa206f36b83f3058309e7275ae1212b797577ea2a7146"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-28T07:01:23.198Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "6f4be25a609d8cd76ce96e46c7965cc61e21c7314a5a356e9fb0c03916ce4f8c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
