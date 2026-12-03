# Candidate Directive: [CD-EA69] Log the CUDA MSM cutoff at startup in cuda builds

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol/snarkOS",
  "source_url": "https://github.com/aleo-labs-protocol/snarkOS",
  "source_version": "17b2ba24",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T00:54:39.105Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aleo-labs-protocol-snarkos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol/snarkOS](https://github.com/aleo-labs-protocol/snarkOS) (Revision: `17b2ba24`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T00:54:39.105Z`  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        BucketMinBasesSource::Environment => {
            Ok(format!("MSM bucket cutoff: {min_bases} bases ({BUCKET_MIN_BASES_VAR})"))
        }
        BucketMinBasesSource::InvalidEnvironment => bail!(
  
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f7fe20e1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T00:54:39.103Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796259279103",
    "title": "Log the CUDA MSM cutoff at startup in cuda builds",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aleo-labs-protocol/snarkOS",
    "source_uri": "https://github.com/aleo-labs-protocol/snarkOS",
    "source_version": "HEAD",
    "content_hash": "9e571867ea5f3af08b6b2ccf640f253c99a4179efb7a8034dc8a7a3ee4ebd9b8"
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
        "Harvested/verified timestamp recorded: 2026-12-03T00:54:39.103Z"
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
  "auth_token": "b465b7c2bcd4a4eeab0eb48da2608ae6e7c149563b765b26a5c19e3ec13061b2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
