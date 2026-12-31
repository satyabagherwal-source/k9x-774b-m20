# Candidate Directive: [CD-RSEH] Graceful Broken-Pipe Presentation Sink Invariant

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-sleepytoken-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T08:51:49.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-sleepytoken-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-sleepytoken-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T08:51:49.568Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-sleepytoken-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Command-line interfaces and logging pipelines that stream events to standard output MUST NOT use bare `println!()` or unhandled `writeln!(std::io::stdout())` macros. All console stream writers MUST trap `std::io::ErrorKind::BrokenPipe` and terminate or suppress console output quietly without triggering an unhandled panic, unwinding abort, or exit status code != 0.

**WHY**:
Standard Unix composition utilities (`head`, `sed`, `grep -q`) close standard input once their read quota or condition is satisfied. When a downstream consumer closes the pipe, the upstream process receives `EPIPE` (on Unix) or broken pipe error on stdout. A raw Rust `println!()` panics upon encountering `ErrorKind::BrokenPipe`, displaying a stack trace and exiting abnormally, which breaks automated shell pipelines and cron jobs.

**WHEN TO APPLY**:
All CLI tools, log replayers, and event monitors that write to stdout/stderr.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};

#[macro_export]
macro_rules! safe_println {
    () => {
        let _ = $crate::ui::safe_print("\n");
    };
    ($($arg:tt)*) => {
        let _ = $crate::ui::safe_print(&format!($($arg)*));
        let _ = $crate::ui::safe_print("\n");
    };
}

pub fn safe_print(s: &str) -> io::Result<()> {
    let mut out = io::stdout().lock();
    match out.write_all(s.as_bytes()) {
        Ok(()) => out.flush(),
        Err(e) if e.kind() == io::ErrorKind::BrokenPipe => {
            // Downstream consumer (e.g. `head -n 5`) closed the pipe.
            // Quietly suppress and return OK to allow caller to terminate gracefully.
            Ok(())
        }
        Err(e) => Err(e),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Unchecked println! in CLI event streaming loops
pub fn replay_events(events: &[Event]) {
    for e in events {
        // DEFECT: Panics with "failed printing to stdout: Broken pipe"
        // when executed in shell pipelines like: `tool replay | head -n 3`
        println!("{}: {}", e.kind, e.msg);
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:51:49.768Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798707109768",
    "title": "Graceful Broken-Pipe Presentation Sink Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman-sleepytoken-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bc9785624ed7f18c7b0a9d627d9f7b721ef696877abc92ae4ef3535dda2d6980"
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
        "Harvested/verified timestamp recorded: 2026-12-31T08:51:49.768Z"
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
  "auth_token": "e8e4efb049f85506fbaf7ad475bca49b2360bf237205d86c7813b38f3e96ff50"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
