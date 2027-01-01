# Candidate Directive: [CD-X36E] Claude account switching with large macOS Keychain logins

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh/zeron",
  "source_url": "https://github.com/zeronsh/zeron",
  "source_version": "fd70631a",
  "license": "MIT",
  "timestamp": "2027-01-01T20:51:27.446Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeronsh-zeron",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh/zeron](https://github.com/zeronsh/zeron) (Revision: `fd70631a`).  
> **License**: MIT | **Timestamp**: `2027-01-01T20:51:27.446Z`  
> **Learning ID**: `learn-github-zeronsh-zeron`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/engine/src/agent_accounts.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `683a4963`: Claude account switching with large macOS Keychain logins. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/engine/src/agent_accounts.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
#[cfg(all(test, target_os = "macos"))]
static SECURITY_TEST_LOCK: tokio::sync::Mutex<()> = tokio::sync::Mutex::const_new(());

                            tracing::warn!(reason = %err, "macOS Keychain could not update the Claude Code login");
) -> (Option<i32>, bool) {
    // security can echo the credentials on failure. Only collect its exit status.
    let Ok(mut child) = tokio::process::Command::new(bin)
        .stderr(std::process::Stdio::null())
    else {
        return (None, false);
    let run = async {
        if let Some(mut pipe) = child.stdin.take() {
            tokio::io::AsyncWriteExt::write_all(&mut pipe, stdin_bytes).await?;
        child.wait().await
    match tokio::time::timeout(timeout, run).await {
        Ok(Ok(status)) => (status.code(), false),
        outcome => {
            (None, outcome.is_err())
    pub(super) enum UpdateCommand {
        Stdin(String),
        DirectHex(String),
    }

    ) -> Result<UpdateCommand, &'static str> {
            "add-generic-password -U -a {} -s {}",
        let room = MAX_UPDATE_LINE
            .checked_sub(prefix.len() + " -X ".len() + suffix.len())
            .ok_or("Keychain account, service or path too long")?
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
) -> (Option<i32>, String, bool) {
    let mut child = match tokio::process::Command::new(bin)
        .stderr(std::process::Stdio::piped())
    {
        Ok(child) => child,
        Err(err) => return (None, err.to_string(), false),
    };
    let stdin = child.stdin.take();
    let stderr = child.stderr.take();
    let payload = stdin_bytes.to_vec();
    let write_in = async move {
        if let Some(mut pipe) = stdin {
            let _ = tokio::io::AsyncWriteExt::write_all(&mut pipe, &payload).await;
            let _ = tokio::io::AsyncWriteExt::shutdown(&mut pipe).await;
        }
    let read_err = async move {
        let mut buf = Vec::new();
        if let Some(mut pipe) = stderr {
            let _ = tokio::io::AsyncReadExt::read_to_end(&mut pipe, &mut buf).await;
        buf
    let outcome = {
        let run = async { tokio::join!(write_in, child.wait(), read_err) };
        tokio::time::timeout(timeout, run).await.ok()
    };
    match outcome {
        Some(((), Ok(status), err)) => (
            status.code(),
            String::from_utf8_lossy(&err).to_string(),
            false,
        ),
        Some(((), Err(err), _)) => {
            let _ = child.kill().aw
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `683a4963` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T20:51:27.444Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798836687444",
    "title": "Claude account switching with large macOS Keychain logins",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh/zeron",
    "source_uri": "https://github.com/zeronsh/zeron",
    "source_version": "HEAD",
    "content_hash": "eff08f8b54967bbdc856bd2dae85a62e250ddd3e023fade212f16c9cd81bfa28"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T20:51:27.444Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2e5f4d93403dfc2a95ea7df245a8fbd2a3d0829d1a19cecfed55f3efc459f8a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
