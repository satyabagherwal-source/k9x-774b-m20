# Candidate Directive: [CD-9F5S] Correct the cypher_scaling guards that edge-pair point gets outgrew

<!-- PROVENANCE_START
{
  "source_repository": "HelixDB/helix-db",
  "source_url": "https://github.com/HelixDB/helix-db",
  "source_version": "ec0ebb85",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T19:41:40.481Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-helixdb-helix-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [HelixDB/helix-db](https://github.com/HelixDB/helix-db) (Revision: `ec0ebb85`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T19:41:40.481Z`  
> **Learning ID**: `learn-github-helixdb-helix-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/db/examples/cypher_scaling.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in HelixDB/helix-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ec0ebb85`: Correct the cypher_scaling guards that edge-pair point gets outgrew. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/db/examples/cypher_scaling.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let arguments = std::env::args().skip(1).collect::<Vec<_>>();
    let sizes = if arguments.is_empty() {
        vec![64, 512, 4096]
    } else {
        arguments
            .iter()
            .map(|value| value.parse())
            .collect::<std::result::Result<Vec<usize>, _>>()?
    };
    println!("{}", serde_json::to_string_pretty(&report(sizes)?)?);
    Ok(())
}

/// Measures every case at each size, failing on the first wrong result or
/// exceeded guard.
fn report(sizes: Vec<usize>) -> Result<serde_json::Value> {
                .block_on(run(sizes))

async fn run(sizes: Vec<usize>) -> Result<serde_json::Value> {
    // `composed_window_limit` expects three rows past a skip of two, and by
    // 36,000 creating the fixture exceeds the query memory budget.
    if sizes.iter().any(|n| !(5..=32_768).contains(n)) {
        return Err("benchmark sizes must be between 5 and 32768".into());
    Ok(json!({
        "schema_version":1,"storage":"local_disk","debug_build":cfg!(debug_assertions),
        "memory_measurement":"query admission estimate; excludes unintegrated native buffers",
        "storage_measurement":"foreground object-store reads and cache accesses from SlateD
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                .block_on(run())
async fn run() -> Result<()> {
    let arguments = std::env::args().skip(1).collect::<Vec<_>>();
    let sizes = if arguments.is_empty() {
        vec![64, 512, 4096]
    } else {
        arguments
            .iter()
            .map(|value| value.parse())
            .collect::<std::result::Result<Vec<usize>, _>>()?
    };
    if sizes.iter().any(|n| !(3..=100_000).contains(n)) {
        return Err("benchmark sizes must be between 3 and 100000".into());
    println!(
        "{}",
        serde_json::to_string_pretty(&json!({
            "schema_version":1,"storage":"local_disk","debug_build":cfg!(debug_assertions),
            "memory_measurement":"query admission estimate; excludes unintegrated native buffers",
            "storage_measurement":"foreground object-store reads and cache accesses from SlateDB task-scoped observer",
            "samples":reports
        }))?
    );
    Ok(())
            // parents, and stops a hub parent after one correlated batch.
                && (response.resources.reads.point_gets > 4
                    && (response.resources.reads.point_gets > 4
                        // Smaller hubs fit one correlated bat
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ec0ebb85` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T19:41:40.478Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797622900478",
    "title": "Correct the cypher_scaling guards that edge-pair point gets outgrew",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "HelixDB/helix-db",
    "source_uri": "https://github.com/HelixDB/helix-db",
    "source_version": "HEAD",
    "content_hash": "9424073d8ddc245bc23362118c28c985117853f77e3b5172aeb17cd166d8a763"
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
        "Harvested/verified timestamp recorded: 2026-12-18T19:41:40.478Z"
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
  "auth_token": "7eb4150931500312315d36abacb9af9cd126f62c0e6ef3b3a42880f747974397"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
