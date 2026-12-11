# Candidate Directive: [CD-2D20] arm the NotFound backoff after 3 misses so app retry ladders pass

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "9fcc3731",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T21:02:28.248Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `9fcc3731`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T21:02:28.248Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/operations/get/op_ctx_task.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9fcc3731`: subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/operations/get/op_ctx_task.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    use crate::operations::not_found_backoff::{ARMED_BASE_WINDOW, ARMING_RECORDS, ARMING_SPAN};
    /// Run `ARMING_RECORDS` client GETs one second apart. Each must walk the
    /// network (nothing is suppressed before the key arms); the last one
    /// arms it.
    async fn arm_with_gets(
        op_manager: &Arc<OpManager>,
        served: &AtomicUsize,
        instance_id: ContractInstanceId,
    ) {
        for i in 0..ARMING_RECORDS {
            if i > 0 {
                tokio::time::advance(Duration::from_secs(1)).await;
            }
            let before = served.load(Ordering::SeqCst);
            assert!(is_not_found(&client_get(op_manager, instance_id).await));
            assert!(
                served.load(Ordering::SeqCst) > before,
                "GET {} reached the network",
                i + 1
            );
        }
        assert!(remaining(op_manager, &instance_id).is_some(), "armed");
    }

        arm_with_gets(&op_manager, &served, instance_id).await;
        // The first two delegate GETs and the third, which arms the key,
        // all walk.
        for _ in 0..ARMING_RECORDS {
            let before = served.load(Ordering::SeqCst);
            
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    use crate::operations::not_found_backoff::BASE_WINDOW;
        let first = client_get(&op_manager, instance_id).await;
        assert!(is_not_found(&first));
        let outcome = delegate_get(
            &op_manager,
            instance_id,
            crate::ring::DemandOrigin::DelegateGet,
        )
        .await;
        assert!(matches!(outcome, SubOpGetOutcome::NotFound(_)));
        assert!(walked >= 1);
        // The next cycle, still inside the first window (at least 24 s).
        tokio::time::advance(Duration::from_secs(10)).await;
        op_manager
            .ring
            .not_found_backoff()
            .record_not_found(instance_id, tokio::time::Instant::now());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9fcc3731` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T21:02:28.246Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797022948246",
    "title": "arm the NotFound backoff after 3 misses so app retry ladders pass",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "4389fde3295f45d73886956ed6d29d498e1c222db46992d49735c4c39103413b"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T21:02:28.246Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "798bf72e26e817384bd72d784efa5640a327495c38942734a03feeb88a66389a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
