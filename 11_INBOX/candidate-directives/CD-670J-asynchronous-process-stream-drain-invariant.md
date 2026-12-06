# Candidate Directive: [CD-670J] Asynchronous Process Stream Drain Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "6b097905",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T10:27:14.563Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `6b097905`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T10:27:14.563Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning subprocesses in systems programming (Rust/Tokio, Node.js child processes, Go), standard output (`stdout`) and standard error (`stderr`) MUST be consumed concurrently via separate reader loops or stream merges prior to awaiting process termination. Code MUST NOT wait for exit while buffers are unread or poll one stream to completion before reading the other.

**WHY**:
Operating system pipes have fixed buffer capacities (typically 64KB on Linux). If the child process writes substantial data to `stderr` while the parent awaits `stdout` (or blocks on `child.wait()`), the pipe buffer fills up. The child process's subsequent `write()` system call blocks indefinitely, causing a deadlock where the parent waits for the child to exit, and the child waits for the parent to read from the pipe.

**WHEN TO APPLY**:
Every CLI tool, build orchestrator, compiler harness, or child-process runner executing third-party toolchains (`npm`, `git`, `cargo`, compilers).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use tokio::io::{AsyncBufReadExt, BufReader};
use tokio::process::Command;
use std::process::Stdio;

pub async fn execute_command_deadlock_free(cmd: &str, args: &[&str]) -> anyhow::Result<()> {
    let mut command = Command::new(cmd);
    command.args(args);
    command.stdout(Stdio::piped());
    command.stderr(Stdio::piped());

    let mut child = command.spawn()?;
    let stdout = child.stdout.take().expect("Failed to open stdout pipe");
    let stderr = child.stderr.take().expect("Failed to open stderr pipe");

    // Concurrently pump both streams to prevent pipe buffer saturation
    let stdout_pump = tokio::spawn(async move {
        let mut reader = BufReader::new(stdout).lines();
        while let Ok(Some(line)) = reader.next_line().await {
            println!("{}", line);
        }
    });

    let stderr_pump = tokio::spawn(async move {
        let mut reader = BufReader::new(stderr).lines();
        while let Ok(Some(line)) = reader.next_line().await {
            eprintln!("{}", line);
        }
    });

    // Await both streams to flush before finalizing child status
    let (stdout_res, stderr_res) = tokio::join!(stdout_pump, stderr_pump);
    stdout_res?;
    stderr_res?;

    let status = child.wait().await?;
    if !status.success() {
        anyhow::bail!("Command failed with exit code: {:?}", status.code());
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Waiting for status before reading stdout/stderr deadlocks 
// if output exceeds pipe buffer size (64KB).
let mut child = command.spawn()?;
let status = child.wait().await?; // DEADLOCK: Child blocks on stdout write!
let mut stdout = Vec::new();
child.stdout.unwrap().read_to_end(&mut stdout).await?;
```

**VERIFICATION METHOD**:
Run an integration test executing a command that emits >128KB to `stdout` and `stderr` concurrently, ensuring execution completes in under 2 seconds without hanging.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:27:14.563Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552834563",
    "title": "Asynchronous Process Stream Drain Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "d7a69565270e11bc6ecf856fe3367e72c0d3cf976f36110cef51ed9ee474aee1"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:27:14.563Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4db75295e625a6a1d8a78c171fed36a166ea52ee97c3e9e3496911c531b8b66f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
