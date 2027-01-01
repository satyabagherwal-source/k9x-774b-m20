# Candidate Directive: [CD-PBS6] GRAPH.COPY no longer blocks the server while it copies

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "d0e62e5d",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T17:57:27.654Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `d0e62e5d`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T17:57:27.654Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/write-authorization.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6aa20b76`: GRAPH.COPY no longer blocks the server while it copies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/write-authorization.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]

    B -->|no, GRAPH.COPY| P[block client, make the copy on the pool,<br/>then take GIL]
    P --> P1{traffic paused,<br/>or READONLY?}
    P1 -->|yes| X4[abort: ReplicaTrafficPaused<br/>or NotAMaster]
    P1 -->|no| P2{destination key<br/>still empty?}
    P2 -->|no| X5[abort: destination key already exists]
    P2 -->|yes| P3([store the copy and propagate])
* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE` and `GRAPH.UDF`
  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. So does `GRAPH.COPY`
  then, which needs no graph lock: it writes a new key. `GRAPH.EFFECT`
| client command, no session (`DELETE` / `RESTORE` / `UDF`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
| client command, no session (`COPY`) | pool | no | **yes**, separately | makes the copy with no lock, then calls `reauthorize_write` under the GIL it stores and replicates the copy under |
| query drainer, `record`, `bulk` (nor
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · COPY · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]
* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE`, `GRAPH.UDF` and `GRAPH.COPY`
  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. `GRAPH.EFFECT`
| client command, no session (`DELETE` / `RESTORE` / `UDF` / `COPY`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
| query drainer, `record`, `bulk` (normal), `constraint` command | `true` | `true` | `WriteFacts::CLIENT`, the default |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6aa20b76` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T17:57:27.651Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798826247651",
    "title": "GRAPH.COPY no longer blocks the server while it copies",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "2435b95e6bf0b15a97ac8eb7593b1b17d07a0edbb82cf912a18417eaa00f12db"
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
        "Harvested/verified timestamp recorded: 2027-01-01T17:57:27.651Z"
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
  "auth_token": "5bd33786e9c73b3e9e4094a3d935873a503500ae96bde5bb13b55b3970cd7af3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
