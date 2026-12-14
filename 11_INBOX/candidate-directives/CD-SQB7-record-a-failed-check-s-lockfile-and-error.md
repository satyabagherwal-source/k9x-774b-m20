# Candidate Directive: [CD-SQB7] record a failed check's lockfile and error

<!-- PROVENANCE_START
{
  "source_repository": "flox/flox",
  "source_url": "https://github.com/flox/flox",
  "source_version": "88d69cab",
  "license": "GPL-2.0",
  "timestamp": "2026-12-14T23:33:57.427Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flox-flox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox/flox](https://github.com/flox/flox) (Revision: `88d69cab`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-14T23:33:57.427Z`  
> **Learning ID**: `learn-github-flox-flox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cli/flox-rust-sdk/src/providers/upgrade_checks.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in flox/flox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `314a5d2a`: check-for-upgrades): record a failed check's lockfile and error. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cli/flox-rust-sdk/src/providers/upgrade_checks.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// The outcome of the last upgrade check
    #[serde(flatten)]
    pub outcome: UpgradeCheckOutcome,
    /// The lockfile that the check upgraded or failed to upgrade.
    pub fn checked_lockfile(&self) -> Option<&Lockfile> {
        match &self.outcome {
            UpgradeCheckOutcome::Succeeded(upgrade_result) => upgrade_result.old_lockfile.as_ref(),
            UpgradeCheckOutcome::Failed(failed_check) => Some(&failed_check.lockfile),
        }
    }

    /// The result of the check, if it succeeded.
    pub fn upgrade_result(&self) -> Option<&UpgradeResult> {
        match &self.outcome {
            UpgradeCheckOutcome::Succeeded(upgrade_result) => Some(upgrade_result),
            UpgradeCheckOutcome::Failed(_) => None,
/// The outcome of an upgrade check.
///
/// Each variant is written under its own key. A successful check keeps the
/// `upgrade_result` key, so its record is unchanged from older CLI versions.
/// Those versions fail to parse a failed check's record, discard it, and
/// check again.
#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
#[allow(clippy::large_enum_variant)] // a guard holds a single record
pub enum UpgradeCheckOutcome {
    #[serde(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// The result of the last upgrade check
    pub upgrade_result: UpgradeResult,
    /// Whether the last upgrade check failed.
    ///
    /// A failed check is still recorded so that the check is not retried
    /// until `last_checked` has aged out.
    /// Its `upgrade_result` is the current lockfile upgraded to itself,
    /// so that it reports no upgrades.
    /// CLI versions that predate this field ignore it and read the record as
    /// a successful check that found no upgrades.
    /// The field is omitted when `false`,
    /// so that successful checks are written exactly as those versions write them.
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub check_failed: bool,
    /// Record a failed upgrade check of `lockfile`, checked now.
    pub fn failed_check(lockfile: Lockfile) -> Self {
        UpgradeInformation {
            last_checked: OffsetDateTime::now_utc(),
            upgrade_result: UpgradeResult {
                old_lockfile: Some(lockfile.clone()),
                new_lockfile: lockfile,
                store_path: None,
            },
            check_failed: true,
            upgrade_result: UpgradeResult {
            },
 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `314a5d2a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T23:33:57.425Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797291237425",
    "title": "record a failed check's lockfile and error",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox/flox",
    "source_uri": "https://github.com/flox/flox",
    "source_version": "HEAD",
    "content_hash": "281a0ec429d7e45652c69546f7dd8a3a1bab6e05b83e07c76abc8c53c8136390"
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
        "Harvested/verified timestamp recorded: 2026-12-14T23:33:57.425Z"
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
  "auth_token": "58f068dfabef0c4f43370cb57880b8e0aa923066f5f11e13245c080315aa2e77"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
