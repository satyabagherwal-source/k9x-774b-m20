# Candidate Directive: [CD-QUW1] Graceful Broken-Pipe Presentation Sink Invariant

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "ede4a956",
  "license": "MIT",
  "timestamp": "2026-12-31T08:51:06.337Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `ede4a956`).  
> **License**: MIT | **Timestamp**: `2026-12-31T08:51:06.337Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Run an integration test spawning the compiled binary piped into a subprocess that reads 1 line and exits immediately:
`sleepytoken replay docs/demo-night | head -n 1`. Assert that the exit status code of the tool is 0 and stderr contains no panic trace.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:51:06.336Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798707066336",
    "title": "Graceful Broken-Pipe Presentation Sink Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "0f3b2ed2da2275e8f6c4307bc39a77d08e0120058dbbe902811acf4bd8d44fe1"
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
        "Harvested/verified timestamp recorded: 2026-12-31T08:51:06.336Z"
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
  "auth_token": "8ef21c35862e29353e501b0f5a6f5f69e988947fd8a585cd0cd06d068679420c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
