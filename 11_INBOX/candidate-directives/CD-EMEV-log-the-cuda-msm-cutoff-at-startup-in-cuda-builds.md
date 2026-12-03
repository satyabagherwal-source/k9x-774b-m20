# Candidate Directive: [CD-EMEV] Log the CUDA MSM cutoff at startup in cuda builds

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol-snarkos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T00:54:54.825Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aleo-labs-protocol-snarkos-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol-snarkos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T00:54:54.825Z`  
> **Learning ID**: `LEARN-EVO-aleo-labs-protocol-snarkos-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cli/src/commands/start.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aleo-labs-protocol/snarkOS. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f7fe20e1`: Log the CUDA MSM cutoff at startup in cuda builds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cli/src/commands/start.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    algorithms::msm::{BUCKET_MIN_BASES_VAR, MinBasesConfigSource, VariableBase},
        // snarkVM reads each MSM cutoff once, at the first call, and replaces an invalid value with the default.
        // Keep these calls before anything that can prove or verify, so that an invalid value stops the node.
        log_msm_cutoff("bucket", BUCKET_MIN_BASES_VAR, VariableBase::bucket_min_bases())?;
        #[cfg(feature = "cuda")]
        log_msm_cutoff("CUDA", snarkvm::algorithms::msm::CUDA_MIN_BASES_VAR, VariableBase::cuda_min_bases())?;
/// Logs the MSM cutoff `name` that snarkVM resolved from the environment variable `var`, or returns an
/// error if its value is invalid.
fn log_msm_cutoff(name: &str, var: &str, (min_bases, source): (usize, MinBasesConfigSource)) -> Result<()> {
    let raw = std::env::var_os(var);
    let line = describe_msm_cutoff(name, var, min_bases, source, raw.as_deref())?;
    info!("{line}");
    Ok(())
}

/// Returns the log line for the MSM cutoff `name`, which is `min_bases` from `source`, or an error if
/// `source` is `InvalidEnvironment`. `raw` is the value of the environment variable `var`, which the error
/// quotes.
fn describe_msm_cutoff(
    name:
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    algorithms::msm::{BUCKET_MIN_BASES_VAR, BucketMinBasesSource, VariableBase},
        // snarkVM reads the MSM bucket cutoff once, at the first call, and replaces an invalid value with the default.
        // Keep this call before anything that can verify a proof, so that an invalid value stops the node.
        let (min_bases, source) = VariableBase::bucket_min_bases();
        let raw = std::env::var_os(BUCKET_MIN_BASES_VAR);
        let msm_bucket_cutoff = describe_msm_bucket_cutoff(min_bases, source, raw.as_deref())?;
        info!("{msm_bucket_cutoff}");
/// Returns the log line for the MSM bucket cutoff `min_bases` from `source`, or an error if `source` is
/// `InvalidEnvironment`. `raw` is the value of `BUCKET_MIN_BASES_VAR`, which the error quotes.
fn describe_msm_bucket_cutoff(min_bases: usize, source: BucketMinBasesSource, raw: Option<&OsStr>) -> Result<String> {
        BucketMinBasesSource::Default => Ok(format!("MSM bucket cutoff: {min_bases} bases (default)")),

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T00:54:54.966Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796259294966",
    "title": "Log the CUDA MSM cutoff at startup in cuda builds",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aleo-labs-protocol-snarkos-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e8724cc718d43abf5f95b81084bc66e558c9338bc29bd67f9112703e06ff6017"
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
        "Harvested/verified timestamp recorded: 2026-12-03T00:54:54.966Z"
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
  "auth_token": "2f0919409384521134540e8020b69b346da5b716672fd1a0f35ae055dc1dbf4e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
