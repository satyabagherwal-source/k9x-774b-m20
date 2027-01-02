# Candidate Directive: [CD-U38Z] Fault-Tolerant CLI Pipeline Stdout Drainage

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-sleepytoken-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:28:57.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-sleepytoken-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-sleepytoken-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:28:57.730Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-sleepytoken-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:28:57.970Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798878537970",
    "title": "Fault-Tolerant CLI Pipeline Stdout Drainage",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman-sleepytoken-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3f118939b2640084f8172412fd31a1eff10fa1224a8017416f80c022c5c19edc"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:28:57.970Z"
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
  "auth_token": "8a83a29421ee5ae9a33655b05708cc95319ed4c7a740e49408f6b46688a5b8aa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
