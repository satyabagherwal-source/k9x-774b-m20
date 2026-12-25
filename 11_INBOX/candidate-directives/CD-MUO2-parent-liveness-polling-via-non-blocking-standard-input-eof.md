# Candidate Directive: [CD-MUO2] Parent-Liveness Polling via Non-Blocking Standard Input EOF

<!-- PROVENANCE_START
{
  "source_repository": "bee-san/Ciphey",
  "source_url": "https://github.com/bee-san/Ciphey",
  "source_version": "a949fd42",
  "license": "MIT",
  "timestamp": "2026-12-25T08:37:58.082Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bee-san-ciphey",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bee-san/Ciphey](https://github.com/bee-san/Ciphey) (Revision: `a949fd42`).  
> **License**: MIT | **Timestamp**: `2026-12-25T08:37:58.082Z`  
> **Learning ID**: `learn-github-bee-san-ciphey`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Long-running, compute-heavy worker processes spawned via stdio IPC MUST spawn an independent supervisor thread that monitors the input stream descriptor (`stdin`) for end-of-file (`EOF`). Upon detecting standard input closure, the worker process MUST execute an immediate, unconditional termination (`process::exit(1)`) rather than waiting for job completion.

**WHY**:
In asynchronous parent-child architectures (e.g., Language Server Protocol, Model Context Protocol, compute worker pools), parent processes can be forcefully killed, crash due to SIGSEGV, or drop the sub-process handle without sending a clean shutdown command. If the child worker runs an unbounded or CPU-intensive computation (such as brute-force cryptanalysis or matrix transformations), it becomes an orphaned zombie process pegged at 100% CPU utilization across all cores, leading to host resource starvation. Standard IPC pipes guarantee that when the parent process exits or closes the pipe handle, the child's `stdin` returns an immediate `EOF` (`read() == 0`).

**WHEN TO APPLY**:
All child process worker engines, CLI background agents, and stdio-driven daemons across Rust, Go, C++, Python, and Node.js.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::Read;
use std::process;
use std::thread;

/// Spawns an unjoinable supervisor thread that terminates the process
/// the instant the parent process drops the stdin handle.
pub fn install_parent_death_watchdog() {
    thread::spawn(|| {
        let mut buffer = [0u8; 64];
        // stdin().read blocks until the parent writes data or closes the file descriptor.
        // In worker mode, no payload follows the initial command line; therefore,
        // any Ok(0) or Err indicates the pipe has broken.
        loop {
            match std::io::stdin().read(&mut buffer) {
                Ok(0) => {
                    // Pipe closed by parent: exit immediately.
                    process::exit(1);
                }
                Ok(_) => {
                    // Stdio worker protocol invariant: worker stdin accepts one command line.
                    // Any unexpected trailing bytes indicate protocol desynchronization.
                    continue;
                }
                Err(_) => {
                    process::exit(1);
                }
            }
        }
    });
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER assume the child process will terminate naturally when the parent crashes.
pub fn run_worker_without_watchdog() {
    let mut command = String::new();
    std::io::stdin().read_line(&mut command).unwrap();
    // VULNERABILITY: If this compute job takes 60 seconds and the parent crashes,
    // this process will spin for 60 seconds on all CPU cores as an orphan.
    run_expensive_combinatorial_search(command);
}
```

**VERIFICATION METHOD**:
Automated integration harness:
```rust
#[tokio::test]
async fn verify_worker_terminates_on_parent_pipe_drop() {
    let mut child = tokio::process::Command::new(env!("CARGO_BIN_EXE_ciphey-mcp"))
        .arg("--worker")
        .stdin(std::process::Stdio::piped())
        .stdout(std::process::Stdio::piped())
        .spawn()
        .expect("failed to spawn worker");

    // Drop the parent stdin pipe explicitly
    drop(child.stdin.take());

    // Worker must exit cleanly within 500ms
    let timeout = tokio::time::timeout(std::time::Duration::from_millis(500), child.wait()).await;
    assert!(timeout.is_ok(), "Worker hung after parent dropped stdin");
    assert!(!timeout.unwrap().unwrap().success());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T08:37:58.081Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798187878081",
    "title": "Parent-Liveness Polling via Non-Blocking Standard Input EOF",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bee-san/Ciphey",
    "source_uri": "https://github.com/bee-san/Ciphey",
    "source_version": "HEAD",
    "content_hash": "77f0f9fc755b21d8a5298a05928544d3d9bb5b1cfc8f013718fb10784aa2a0ce"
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
        "Harvested/verified timestamp recorded: 2026-12-25T08:37:58.081Z"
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
  "auth_token": "4637049f78c385933bf6b2e2b0b0aab66f1a740ae4e0570a8fb2e46140653a7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
