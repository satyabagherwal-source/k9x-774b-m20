# Candidate Directive: [CD-3H0C] test(core-oracle): queue the lock wait test's sessions in a fixed order

<!-- PROVENANCE_START
{
  "source_repository": "TableProApp/TablePro",
  "source_url": "https://github.com/TableProApp/TablePro",
  "source_version": "f3d95625",
  "license": "AGPL-3.0",
  "timestamp": "2027-01-01T09:44:34.524Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tableproapp-tablepro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [TableProApp/TablePro](https://github.com/TableProApp/TablePro) (Revision: `f3d95625`).  
> **License**: AGPL-3.0 | **Timestamp**: `2027-01-01T09:44:34.524Z`  
> **Learning ID**: `learn-github-tableproapp-tablepro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/crates/drivers/oracle/tests/integration/activity.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3ef4fdc0`: test(core-oracle): queue the lock wait test's sessions in a fixed order. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/crates/drivers/oracle/tests/integration/activity.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
use tokio::time::Instant;
    CALL, Events, connect, dial, fixture_options_as, run, run_ok, run_with, scalar, session, start, statement, text,
    within,
// What is waiting once `count` sessions have for a second, or after 15 seconds whatever there is.
async fn waiting(connection: &dyn Connection, count: usize) -> Vec<LockWait> {
    let limit = Instant::now() + Duration::from_secs(15);
    loop {
        let seen = waits(connection).await.expect("the lock waits");
        let shown = seen.len() == count && seen.iter().all(|wait| wait.seconds.is_some_and(|waited| waited >= 1));
        if shown || Instant::now() >= limit {
            return seen;
        }
        tokio::time::sleep(Duration::from_millis(50)).await;
    }
}

fn held_up() -> RunOptions {
    RunOptions::new(CancellationToken::new()).with_deadline(Some(Duration::from_secs(60)))
}

    // Whoever asks first gets the table first, and LOCK TABLE leaves a transaction open that the UPDATE would wait for.
    let locked = async {
        waiting(admin.as_ref(), 1).await;
        let watching = async {
            let seen = waiting(admin.as_ref(), 2).await;
            run_ok(holding.as_ref(), "ROLLBACK").await;
        
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    CALL, Events, connect, dial, fixture_options_as, run, run_ok, scalar, session, start, statement, text, within,
    let watching = async {
        let mut seen = Vec::new();
        for _ in 0..200 {
            seen = waits(admin.as_ref()).await.expect("the lock waits");
            if seen.len() == 2 && seen.iter().all(|wait| wait.seconds.is_some_and(|waited| waited >= 1)) {
                break;
            }
            tokio::time::sleep(Duration::from_millis(50)).await;
        }
        run_ok(holding.as_ref(), "ROLLBACK").await;
        seen
    let (_, _, seen) = tokio::join!(
        run_ok(updating.as_ref(), "UPDATE held SET note = 2 WHERE id = 1"),
        run_ok(locking.as_ref(), "LOCK TABLE held IN EXCLUSIVE MODE"),
        watching
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3ef4fdc0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:44:34.521Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798796674521",
    "title": "test(core-oracle): queue the lock wait test's sessions in a fixed order",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "TableProApp/TablePro",
    "source_uri": "https://github.com/TableProApp/TablePro",
    "source_version": "HEAD",
    "content_hash": "c7be568339983c27a4e8d640b33baccd19e6a17f9473f2bc8d5b15ec29fde2a7"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:44:34.521Z"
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
  "auth_token": "206dd29ca45182669b8657909470ef2c3060ae6a4de8935e6e24ac841f8c0ecd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
