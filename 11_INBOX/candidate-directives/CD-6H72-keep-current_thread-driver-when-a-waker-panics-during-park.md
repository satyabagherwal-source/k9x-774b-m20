# Candidate Directive: [CD-6H72] keep current_thread driver when a waker panics during park

<!-- PROVENANCE_START
{
  "source_repository": "tokio-rs/tokio",
  "source_url": "https://github.com/tokio-rs/tokio",
  "source_version": "33148bdf",
  "license": "MIT",
  "timestamp": "2026-12-12T15:45:24.878Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tokio-rs-tokio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tokio-rs/tokio](https://github.com/tokio-rs/tokio) (Revision: `33148bdf`).  
> **License**: MIT | **Timestamp**: `2026-12-12T15:45:24.878Z`  
> **Learning ID**: `learn-github-tokio-rs-tokio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tokio/src/runtime/scheduler/current_thread/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tokio-rs/tokio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d4bd7064`: rt: keep current_thread driver when a waker panics during park. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tokio/src/runtime/scheduler/current_thread/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            core = self.park_internal(core, handle, None);
            core = self.park_internal(core, handle, Some(Duration::from_millis(0)));
        self.park_internal(core, handle, Some(Duration::from_millis(0)))
        mut core: Box<Core>,
        let mut guard = DriverGuard {
            core: &self.core,
            driver: Some(core.driver.take().expect("driver missing")),
        };

        let (mut core, ()) = self.enter(core, || {
            let driver = guard.driver.as_mut().unwrap();
        core.driver = guard.driver.take();
// ===== DriverGuard =====

/// Puts the driver back into the core if parking unwinds.
///
/// While parked, the driver is moved out of the core, and the core is stored
/// in the scheduler context. A waker invoked by the driver (for example when
/// a timer fires) may panic. Without this guard the driver would be dropped
/// during unwinding, and `CoreGuard` would return a core without a driver,
/// leaving the runtime unable to park again.
struct DriverGuard<'a> {
    core: &'a RefCell<Option<Box<Core>>>,
    driver: Option<Driver>,
}

impl Drop for DriverGuard<'_> {
    fn drop(&mut self) {
        let Some(driver) = self.driver.take() else 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let mut driver = core.driver.take().expect("driver missing");

            core = self.park_internal(core, handle, &mut driver, None);
            core = self.park_internal(core, handle, &mut driver, Some(Duration::from_millis(0)));
        core.driver = Some(driver);
        let mut driver = core.driver.take().expect("driver missing");

        core = self.park_internal(core, handle, &mut driver, Some(Duration::from_millis(0)));

        core.driver = Some(driver);
        core
        core: Box<Core>,
        driver: &mut Driver,
        let (core, ()) = self.enter(core, || {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d4bd7064` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T15:45:24.877Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797090324877",
    "title": "keep current_thread driver when a waker panics during park",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tokio-rs/tokio",
    "source_uri": "https://github.com/tokio-rs/tokio",
    "source_version": "HEAD",
    "content_hash": "64a247840d4b39bfabd18f0999a59b707d60610cc25cd8405be74b509dd42c14"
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
        "Harvested/verified timestamp recorded: 2026-12-12T15:45:24.877Z"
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
  "auth_token": "3f87cfd989a90b949bc93eeb0c67f978ad080b512fc6650ea727ecdd230b795d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
