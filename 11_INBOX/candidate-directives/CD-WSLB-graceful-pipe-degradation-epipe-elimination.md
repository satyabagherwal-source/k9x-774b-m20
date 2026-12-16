# Candidate Directive: [CD-WSLB] Graceful Pipe Degradation (EPIPE Elimination)

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp-bat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:16:39.950Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sharkdp-bat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp-bat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:16:39.950Z`  
> **Learning ID**: `LEARN-EVO-sharkdp-bat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:40.127Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409000127",
    "title": "Graceful Pipe Degradation (EPIPE Elimination)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp-bat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d42be22146e63e3446904707f3a4e43d750e6e9c054f2185caa1a398bdfc270d"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:40.127Z"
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
  "auth_token": "cddcae7277d035b7ccff7ee1625e0280ff8cdbea9809be48028c89b734e3bb38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
