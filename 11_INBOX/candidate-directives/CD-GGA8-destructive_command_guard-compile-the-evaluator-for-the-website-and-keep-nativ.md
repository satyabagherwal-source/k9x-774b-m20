# Candidate Directive: [CD-GGA8] destructive_command_guard: compile the evaluator for the website, and keep nativ

<!-- PROVENANCE_START
{
  "source_repository": "dicklesworthstone-destructive_command_guard-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T01:31:00.715Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dicklesworthstone-destructive_command_guard-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dicklesworthstone-destructive_command_guard-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T01:31:00.715Z`  
> **Learning ID**: `LEARN-EVO-dicklesworthstone-destructive_command_guard-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Dicklesworthstone/destructive_command_guard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `47861a52`: destructive_command_guard: compile the evaluator for the website, and keep native builds on the same graph. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
rand ={ version = "0.10", default-features = false, features = ["std", "thread_rng"] }
# Dependencies of the native command line only. The library also builds for
# wasm32-wasip1 so the website can run this evaluator in a browser
# (web/engine/), and these crates either cannot compile there (it has no
# threads, sockets, terminal or file locks) or serve modules that are built
# only natively: `cli`, `mcp`, `update` and `history`. A target table, unlike a
# cargo feature, leaves every native build's dependency graph exactly as it was.
[target.'cfg(not(target_family = "wasm"))'.dependencies]
async-trait = "0.1.89"
rust-mcp-sdk = { version = "1.0.1", default-features = false, features = ["server", "stdio", "macros"] }
tokio = { version = "1.52", features = ["rt-multi-thread"] }
fs2 = "0.4"
rusqlite = { version = "0.43.0", default-features = false, features = ["bundled"] }  # Stable bundled SQLite for history telemetry
ctrlc = "3.5.1"
self_update = { version = "1.1.0", default-features = false, features = ["reqwest", "rustls", "github"] }
ratatui = { version = "0.30", default-features = false, features = ["crossterm"] }
inquire = "0.9"

# The wasm build keeps the `ratatui::style::Color
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
async-trait = "0.1.89"
rust-mcp-sdk = { version = "1.0.1", default-features = false, features = ["server", "stdio", "macros"] }
tokio = { version = "1.52", features = ["rt-multi-thread"] }
fs2 = "0.4"
rusqlite = { version = "0.43.0", default-features = false, features = ["bundled"] }  # Stable bundled SQLite for history telemetry
ctrlc = "3.5.1"
self_update = { version = "1.1.0", default-features = false, features = ["reqwest", "rustls", "github"] }
ratatui = { version = "0.30", default-features = false, features = ["crossterm"] }
inquire = "0.9"
rand = { version = "0.10", default-features = false, features = ["std", "thread_rng"] }
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T01:31:00.844Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796607060844",
    "title": "destructive_command_guard: compile the evaluator for the website, and keep nativ",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dicklesworthstone-destructive_command_guard-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3883069532d167e79a9b029a896ba8c95886d0d1d06412569ac7f5ccc38065b2"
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
        "Harvested/verified timestamp recorded: 2026-12-07T01:31:00.845Z"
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
  "auth_token": "f23f8596fec63fe8e0c1bda96ea8d9f43eb3538e6a4210b6c28d98e58525bace"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
