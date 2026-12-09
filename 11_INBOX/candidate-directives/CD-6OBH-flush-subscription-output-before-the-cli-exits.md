# Candidate Directive: [CD-6OBH] Flush subscription output before the CLI exits

<!-- PROVENANCE_START
{
  "source_repository": "clockworklabs/SpacetimeDB",
  "source_url": "https://github.com/clockworklabs/SpacetimeDB",
  "source_version": "ee46ac0a",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T12:38:35.933Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clockworklabs-spacetimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clockworklabs/SpacetimeDB](https://github.com/clockworklabs/SpacetimeDB) (Revision: `ee46ac0a`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T12:38:35.933Z`  
> **Learning ID**: `learn-github-clockworklabs-spacetimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/cli/src/subcommands/subscribe.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in clockworklabs/SpacetimeDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ee46ac0a`: Flush subscription output before the CLI exits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/cli/src/subcommands/subscribe.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use tokio::io::{AsyncWriteExt, Stdout};
    async fn await_initial_update(&mut self, module_def: Option<&ModuleDef>, stdout: &mut Stdout) -> Result<(), Error> {
            Self::V3 { ws, pending } => await_initial_update_v3(ws, pending, module_def, stdout).await,
            Self::V1 { ws } => await_initial_update_v1(ws, module_def, stdout).await,
        stdout: &mut Stdout,
                consume_transaction_updates_v3(ws, pending, num, module_def, num_received, stdout).await
            Self::V1 { ws } => consume_transaction_updates_v1(ws, num, module_def, num_received, stdout).await,
    let mut stdout = tokio::io::stdout();
        conn.await_initial_update(print_initial_update.then_some(&module_def), &mut stdout)
        conn.consume_transaction_updates(num, &module_def, &num_received, &mut stdout)
            .await
    // Wait for the final Tokio stdout write before the runtime shuts down.
    let flush = stdout.flush().await;
    .and(flush.map_err(Error::from))
async fn await_initial_update_v1<S>(
    ws: &mut S,
    module_def: Option<&ModuleDef>,
    stdout: &mut Stdout,
) -> Result<(), Error>
                    stdout.write_all(output.as_bytes()).await?;
    stdout:
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use tokio::io::AsyncWriteExt;
    async fn await_initial_update(&mut self, module_def: Option<&ModuleDef>) -> Result<(), Error> {
            Self::V3 { ws, pending } => await_initial_update_v3(ws, pending, module_def).await,
            Self::V1 { ws } => await_initial_update_v1(ws, module_def).await,
                consume_transaction_updates_v3(ws, pending, num, module_def, num_received).await
            Self::V1 { ws } => consume_transaction_updates_v1(ws, num, module_def, num_received).await,
        conn.await_initial_update(print_initial_update.then_some(&module_def))
        conn.consume_transaction_updates(num, &module_def, &num_received).await
async fn await_initial_update_v1<S>(ws: &mut S, module_def: Option<&ModuleDef>) -> Result<(), Error>
                    tokio::io::stdout().write_all(output.as_bytes()).await?
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ee46ac0a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T12:38:35.931Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796819915931",
    "title": "Flush subscription output before the CLI exits",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "clockworklabs/SpacetimeDB",
    "source_uri": "https://github.com/clockworklabs/SpacetimeDB",
    "source_version": "HEAD",
    "content_hash": "97c88e5cfe31752712c237f9695f89610554ffeb96d8d4cc8edbe170196996e0"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T12:38:35.931Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "5ff57091afe1306cbf524070aca3f8bbbbc086e3d47517f2e9c0e84e065473b5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
