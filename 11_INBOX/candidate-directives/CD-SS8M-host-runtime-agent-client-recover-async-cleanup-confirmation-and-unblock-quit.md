# Candidate Directive: [CD-SS8M] host-runtime,agent,client): recover async cleanup confirmation and unblock quit

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "11126592",
  "license": "Apache-2.0",
  "timestamp": "2026-12-07T15:12:25.079Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `11126592`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-07T15:12:25.079Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `platform/host-runtime/src/application.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6d55fb5`: host-runtime,agent,client): recover async cleanup confirmation and unblock quit during refresh. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `platform/host-runtime/src/application.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Optional event-driven confirmation after a failed close whose only
    /// remaining work is asynchronously settling retained scopes. Returning
    /// Ok(()) attests that all physical cleanup for this activation has now
    /// settled; cancellation never substitutes for confirmation.
    fn cleanup_recovery(&self) -> Option<BoxFuture<'static, Result<()>>> {
        None
    }
            if let Some(error) = snapshot.cleanup_error {
                if let Some(error) = snapshot
                    .instances
                    .iter()
                    .find(|s| s.activation.instance() == id && s.phase == Phase::Retiring)
                    .and_then(|s| s.failures.first().cloned())
                {
                    return Err(error);
                }
                return Err(snapshot
                    .cleanup_error
                    .unwrap_or_else(|| "Host instance is unavailable".into()));
                        return Err(snapshot
                            .cleanup_error
                            .unwrap_or_else(|| "UI consumer is unavailable".into()));
                    updates.changed().await.map_err(|_| {
                        "Host owner d
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            if snapshot.starting
                && let Some(error) = snapshot.cleanup_error
            {
                return Err("Host instance is unavailable".into());
                        return Err("UI consumer is unavailable".into());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6d55fb5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T15:12:25.077Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796656345077",
    "title": "host-runtime,agent,client): recover async cleanup confirmation and unblock quit",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "f38ec64ef37c9870df420f0c038ef25314dd23aed9c1a6a8f6c3bb8892483539"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-07T15:12:25.077Z"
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
  "auth_token": "b88def3151bd3203712fb7bb81c8b5e363161aff0c61ff1fffd18b8f64f989b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
