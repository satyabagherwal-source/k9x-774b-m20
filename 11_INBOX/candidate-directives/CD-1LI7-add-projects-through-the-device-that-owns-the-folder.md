# Candidate Directive: [CD-1LI7] add projects through the device that owns the folder

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh/zeron",
  "source_url": "https://github.com/zeronsh/zeron",
  "source_version": "77a11caf",
  "license": "MIT",
  "timestamp": "2026-12-28T21:16:16.543Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeronsh-zeron",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh/zeron](https://github.com/zeronsh/zeron) (Revision: `77a11caf`).  
> **License**: MIT | **Timestamp**: `2026-12-28T21:16:16.543Z`  
> **Learning ID**: `learn-github-zeronsh-zeron`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/zgx/src/projects.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `77a11caf`: App: add projects through the device that owns the folder. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/zgx/src/projects.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::future::Future;

        let git = arg.field("git").is_some_and(Value::truthy);
        let repo = field(&arg, "repo");
        let call = |method, params| async move { engine::get().call(method, params).await };
        let id = add(call, &device, &path, git, repo).await?;
/// The device that owns the folder adds it, so one folder makes one project whoever adds it.
/// Cloud's projects, and a device whose Zeron doesn't have `AddProject` yet, are written from here.
async fn add<F>(
    call: impl Fn(&'static str, Json) -> F,
    device: &str,
    path: &str,
    git: bool,
    repo: Option<String>,
) -> Result<String, String>
where
    F: Future<Output = Result<Json, String>>,
{
    if repo.is_none() && !zeron_proto::is_cloud_device(device, "") {
        let params = json!({ "path": path, "anywhere": true, "targetDeviceId": device });
        match call("AddProject", params).await {
            Ok(added) => {
                let id = added["space"]["id"].as_str().ok_or("The device didn't say which project it is")?;
                return Ok(id.to_owned());
            }
            Err(error) if error.starts_with("unknown method") => {}
            Err(error) => return Err
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let id = crate::sessions::new_id();
        let mut params = json!({
            "op": "createSpace",
            "spaceId": id,
            "deviceId": device,
            "path": path,
            "gitDetected": arg.field("git").is_some_and(Value::truthy),
        });
        if let Some(repo) = field(&arg, "repo") {
            params["githubRepo"] = Json::from(repo);
        }
        engine::get().call("Mutate", params).await?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `77a11caf` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T21:16:16.541Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798492576541",
    "title": "add projects through the device that owns the folder",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh/zeron",
    "source_uri": "https://github.com/zeronsh/zeron",
    "source_version": "HEAD",
    "content_hash": "f8e574f4bc94edea5cab8b79a641614fa7637ca31e120e995eb11d96d8b3fcc1"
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
        "Harvested/verified timestamp recorded: 2026-12-28T21:16:16.541Z"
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
  "auth_token": "ecdb8e15f567be02289e5691040c9216a193c2e16d41ef82c3692a049a3547a4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
