# Candidate Directive: [CD-LK6A] Robust Linux `/proc/[pid]/stat` Tokenization via Right-to-Left Delimiter Scanning

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T10:30:12.164Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T10:30:12.164Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing `/proc/[pid]/stat` on Linux systems, parsers **MUST NOT** split the raw string on whitespace from the left. Parsers **MUST** search for the rightmost closing parenthesis `)` (e.g., using `rsplit_once(')')`) to isolate the executable name (`comm`), and parse subsequent whitespace-delimited fields strictly from the remaining suffix.

**WHY**:
Under Linux, the second field `comm` (process name) is enclosed in parentheses but can legally contain spaces, newline characters, and arbitrary parentheses injected by the binary or altered via `prctl(PR_SET_NAME)` / writing to `/proc/self/comm`. Examples include `npm exec (job)` or `worker Z) R`. A left-to-right whitespace split shifts field indices arbitrarily. If the process state token (the 3rd field in stat specs, immediately following `comm`) is misparsed as a process name fragment, zombie processes (`Z`) or transitioning states (`X`) will be misclassified as active running processes (`R`/`S`). In daemon watchers, this causes CPU starvation loops, infinite retry guard resets, and multi-gigabyte log generation.

**WHEN TO APPLY**:
Any systems-level tool, supervisor, process manager, container runtime, or diagnostics agent written in any language (Rust, Go, C, Python) reading Linux `/proc/<pid>/stat`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ProcStatus {
    Running,
    Zombie,
    AboutToBeZombie,
    Dead,
}

pub fn parse_pid_status_linux(stat: &str) -> Option<ProcStatus> {
    // comm is parenthesized: "<pid> (<comm>) <state> ..."
    // comm may contain spaces and parentheses; remaining fields cannot contain ')'.
    // Therefore, the LAST occurrence of ')' strictly ends the comm field.
    let (_, fields) = stat.rsplit_once(')')?;
    let state = fields.split_whitespace().next()?;
    
    match state.as_bytes() {
        b"X" | b"x" => Some(ProcStatus::AboutToBeZombie),
        b"Z" => Some(ProcStatus::Zombie),
        [_] => Some(ProcStatus::Running),
        _ => None,
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_handles_spaces_and_parentheses_in_comm() {
        let sample = "199482 (npm exec (ng test)) Z 2765 0 0 0";
        assert_eq!(parse_pid_status_linux(sample), Some(ProcStatus::Zombie));
        
        let sample_tricky = "123 (worker ) Z) R 1 0 0";
        assert_eq!(parse_pid_status_linux(sample_tricky), Some(ProcStatus::Running));
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:12.318Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812212318",
    "title": "Robust Linux `/proc/[pid]/stat` Tokenization via Right-to-Left Delimiter Scanning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox-flox-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e03ce97c837b52923a0979b20780fd2d48410d1e53374c2abbb49b77291084b7"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:12.319Z"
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
  "auth_token": "ec011ef03aaeb3bcb7c565f91b5486314e38c35e5de8b40d9aba771a9eb5ae08"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
