# Candidate Directive: [CD-OYJ6] Fault-Tolerant CLI Pipeline Stdout Drainage

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "53d09fa0",
  "license": "MIT",
  "timestamp": "2027-01-02T08:24:58.578Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `53d09fa0`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:24:58.578Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing streaming output or logging engines in CLI applications, writes to `std::io::Stdout` MUST NOT use panicking macros like `println!` or `flush().unwrap()`. Output layers MUST handle `std::io::ErrorKind::BrokenPipe` by quietly terminating emission loops without panicking or bubbling unhandled errors.

**WHY**:
In Unix and POSIX-compliant environments, piping a CLI tool's output to consumers that terminate early (such as `head -n 3`, `grep -q`, or pager utilities) causes the operating system to close the reading end of the anonymous pipe. Subsequent writes to the closed file descriptor trigger `SIGPIPE` or return `EPIPE` (`ErrorKind::BrokenPipe`). Using `println!` in Rust triggers an unconditional thread panic: `fatal runtime error: failed printing to stdout: Broken pipe`.

**WHEN TO APPLY**:
All CLI utilities emitting records, logs, replays, or summaries to standard output.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};

#[macro_export]
macro_rules! safe_println {
    () => {
        let _ = writeln!(::std::io::stdout());
    };
    ($($arg:tt)*) => {{
        let stdout = ::std::io::stdout();
        let mut handle = stdout.lock();
        if let Err(e) = writeln!(handle, $($arg)*) {
            if e.kind() == ::std::io::ErrorKind::BrokenPipe {
                // Pipe consumer has disconnected; terminate cleanly.
                ::std::process::exit(0);
            }
        }
    }};
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct reliance on unhandled standard output writes.
pub fn log_event(event: &str) {
    // If receiver terminates (e.g. `sleepytoken replay | head -n 1`), this line panics.
    println!("{event}");
    std::io::stdout().flush().unwrap(); // PANIC: Broken pipe
}
```

**VERIFICATION METHOD**:
Verify via integration harness executing binary output piped into an early-exiting subprocess:
```bash
cargo build --release
./target/release/sleepytoken replay docs/demo-night | head -n 1
# Verify exit status code is 0, not 101 or 141 (SIGPIPE crash)
echo $?
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:24:58.577Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798878298577",
    "title": "Fault-Tolerant CLI Pipeline Stdout Drainage",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "3b894940ce06644b9a7a4bf29189c7d740f7771af601b35a44c34ef16893ca1e"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:24:58.577Z"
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
  "auth_token": "57ccc821de9cd52255f6ba096d31472db6e62ada72c3f2c83f1f00551b7e7d1f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
