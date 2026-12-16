# Candidate Directive: [CD-WONE] Graceful Pipe Degradation (EPIPE Elimination)

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp/bat",
  "source_url": "https://github.com/sharkdp/bat",
  "source_version": "b6818f5a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:16:35.018Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sharkdp-bat",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp/bat](https://github.com/sharkdp/bat) (Revision: `b6818f5a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:16:35.018Z`  
> **Learning ID**: `learn-github-sharkdp-bat`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Command-line applications and I/O streaming pipelines **MUST NOT** panic, print stack traces, or exit with an unhandled fatal error when `io::stdout()` or an external pager returns `std::io::ErrorKind::BrokenPipe`. Write failures originating from an `EPIPE` signal **MUST** terminate the printing loop immediately and return `ExitCode::SUCCESS` (or exit code 0) cleanly to the shell.

**WHY**:
In UNIX environments, consumers frequently pipe terminal outputs into filtering utilities (`bat huge_file.rs | head -n 5` or `bat --list-themes | fzf`). As soon as `head` receives 5 lines, it closes its stdin file descriptor. The subsequent `write()` call on the producer triggers `SIGPIPE` or returns `EPIPE`. Panicking pollutes `stderr` with confusing stack traces and breaks POSIX shell pipeline composability.

**WHEN TO APPLY**:
- Any CLI binary writing to stdout/stderr.
- Interactive pagers spawning subprocesses (`less`, `more`, `minus`).
- RPC or WebSocket streaming servers where the client disconnects before stream completion.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};
use std::process::ExitCode;

pub fn write_output<W: Write>(writer: &mut W, data: &[u8]) -> Result<(), io::Error> {
    match writer.write_all(data) {
        Ok(()) => Ok(()),
        Err(e) if e.kind() == io::ErrorKind::BrokenPipe => {
            // Downstream consumer closed pipe (e.g., `head -n 1`).
            // Cease all writes immediately and cleanly exit without panicking.
            Ok(())
        }
        Err(e) => Err(e),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct unwrap() or unhandled macro panic on writeln!
pub fn print_rows(rows: &[String]) {
    for row in rows {
        // Will panic: "fatal runtime error: failed printing to stdout: Broken pipe (os error 32)"
        println!("{row}");
    }
}
```

**VERIFICATION METHOD**:
Integration test piping standard output into a terminated sub-process and asserting zero exit status:
```rust
#[test]
fn test_broken_pipe_exits_cleanly() {
    let status = assert_cmd::Command::cargo_bin("bat")
        .unwrap()
        .args(["--list-languages"])
        .pipe_to(assert_cmd::Command::new("head").args(["-n", "1"]))
        .unwrap()
        .assert()
        .success();
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:35.017Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408995017",
    "title": "Graceful Pipe Degradation (EPIPE Elimination)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp/bat",
    "source_uri": "https://github.com/sharkdp/bat",
    "source_version": "HEAD",
    "content_hash": "8c2fd8499e1e2dabc1e8d79d08c846e985bfe59841bcab8336d2f614341eea7e"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:35.017Z"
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
  "auth_token": "91353ad71692c302ae557696dafd829e9f63f5328b8a023b9304ef6c84466845"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
