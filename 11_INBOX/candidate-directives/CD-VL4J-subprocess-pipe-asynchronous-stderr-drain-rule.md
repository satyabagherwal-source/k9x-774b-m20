# Candidate Directive: [CD-VL4J] Subprocess Pipe Asynchronous Stderr Drain Rule

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "0f7fedaa",
  "license": "MIT",
  "timestamp": "2026-12-22T11:13:42.835Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `0f7fedaa`).  
> **License**: MIT | **Timestamp**: `2026-12-22T11:13:42.835Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning a child process whose stdout is streamed synchronously across an operating system pipe, the parent process MUST NOT leave `stderr` unbuffered or read it sequentially after stdout closes. The parent MUST either redirect `stderr` to `Stdio::null()`, or spawn an asynchronous reader thread draining `stderr` into a strictly bounded memory buffer concurrently with stdout consumption.

**WHY**:
Operating system pipes maintain finite kernel buffers (e.g., 64 KiB on Linux, 16 KiB on macOS). If a child process emits diagnostic messages or warnings exceeding the pipe buffer capacity on `stderr` while writing its primary data payload to `stdout`, the child will block on `write(2)` to `stderr`. If the parent is blocked waiting for data on `stdout`, both processes enter an unrecoverable deadlock. Reading `stderr` only after `stdout` returns EOF is an anti-pattern that guarantees pipeline freezing on heavy diagnostic outputs.

**WHEN TO APPLY**:
Any systems-level software, CLI tool, or daemon (Rust, Go, C++, Python) that shells out to subprocesses (`git`, `ffmpeg`, `tar`, `compiler`) and processes standard output incrementally or in a streaming loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{BufReader, Read};
use std::process::{Child, Command, Stdio};
use std::thread::{self, JoinHandle};
use anyhow::{Context, Result, bail};

const STDERR_CAP_BYTES: usize = 8192;

pub struct SafeProcessStream {
    child: Child,
    pub stdout_reader: BufReader<std::process::ChildStdout>,
    stderr_handle: Option<JoinHandle<Vec<u8>>>,
}

impl SafeProcessStream {
    pub fn spawn(mut cmd: Command) -> Result<Self> {
        let mut child = cmd
            .stdout(Stdio::piped())
            .stderr(Stdio::piped())
            .spawn()
            .context("failed spawning child command")?;

        let stdout = child.stdout.take().context("missing child stdout handle")?;
        let mut stderr = child.stderr.take().context("missing child stderr handle")?;

        // Concurrently drain stderr in a separate OS thread to avoid OS pipe deadlock
        let stderr_handle = thread::spawn(move || {
            let mut captured = Vec::new();
            let mut chunk = [0u8; 4096];
            while let Ok(n) = stderr.read(&mut chunk) {
                if n == 0 {
                    break;
                }
                let remaining = STDERR_CAP_BYTES.saturating_sub(captured.len());
                if remaining > 0 {
                    captured.extend_from_slice(&chunk[..n.min(remaining)]);
                }
            }
            captured
        });

        Ok(Self {
            child,
            stdout_reader: BufReader::with_capacity(65536, stdout),
            stderr_handle: Some(stderr_handle),
        })
    }

    pub fn finish(mut self) -> Result<()> {
        let status = self.child.wait()?;
        let stderr_data = self
            .stderr_handle
            .take()
            .and_then(|h| h.join().ok())
            .unwrap_or_default();

        if !status.success() {
            let err_msg = String::from_utf8_lossy(&stderr_data);
            bail!("Process failed with status {status}: {}", err_msg.trim());
        }
        Ok(())
    }
}

impl Drop for SafeProcessStream {
    fn drop(&mut self) {
        // Ensure child does not remain orphaned if dropped before completion
        let _ = self.child.kill();
        let _ = self.child.wait();
        if let Some(handle) = self.stderr_handle.take() {
            let _ = handle.join();
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct sequential read of stdout followed by stderr read
// Causes catastrophic process deadlock if child stderr fills 64KB kernel buffer!
let mut child = Command::new("git")
    .args(["log", "-p"])
    .stdout(Stdio::piped())
    .stderr(Stdio::piped())
    .spawn()?;

// DEADLOCK: child blocked writing 65KB warning to stderr; parent blocked reading stdout!
let mut stdout_content = Vec::new();
child.stdout.as_mut().unwrap().read_to_end(&mut stdout_content)?;

// Parent never reaches this line:
let mut stderr_content = Vec::new();
child.stderr.as_mut().unwrap().read_to_end(&mut stderr_content)?;
```

**VERIFICATION METHOD**:
Execute an integration test spawning a mock binary or shell command that writes 128 KiB to standard error and 128 KiB to standard output simultaneously:
```bash
python3 -c 'import sys; sys.stderr.write("E" * 131072); sys.stdout.write("O" * 131072)'
```
Verify via `cargo test` that the stream reader terminates in `< 500ms` without timing out or deadlocking.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:13:42.832Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797938022832",
    "title": "Subprocess Pipe Asynchronous Stderr Drain Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "bb60928f96080c37ba35690d4faf667cf9c066d6a4d59b0289de8f67e67a913c"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:13:42.832Z"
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
  "auth_token": "ec7a84d1bd683828374b098a40f590d22f615ae7f911d3bad825909b605435ae"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
