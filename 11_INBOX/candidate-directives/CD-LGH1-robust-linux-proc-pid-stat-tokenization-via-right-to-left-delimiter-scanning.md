# Candidate Directive: [CD-LGH1] Robust Linux `/proc/[pid]/stat` Tokenization via Right-to-Left Delimiter Scanning

<!-- PROVENANCE_START
{
  "source_repository": "flox/flox",
  "source_url": "https://github.com/flox/flox",
  "source_version": "a583b2b6",
  "license": "GPL-2.0",
  "timestamp": "2026-12-09T10:30:07.525Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flox-flox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox/flox](https://github.com/flox/flox) (Revision: `a583b2b6`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-09T10:30:07.525Z`  
> **Learning ID**: `learn-github-flox-flox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER tokenize /proc/<pid>/stat by whitespace from the start!
pub fn bad_parse_pid_status_linux(stat: &str) -> Option<ProcStatus> {
    // BUG: If comm is "(npm exec)", fields[1] = "(npm", fields[2] = "exec)"
    // fields.nth(2) yields "exec)", extracting 'e' instead of state 'Z'.
    stat.split_whitespace()
        .nth(2)
        .and_then(|token| token.as_bytes().first())
        .map(|&b| match b {
            b'Z' => ProcStatus::Zombie,
            _ => ProcStatus::Running,
        })
}
```

**VERIFICATION METHOD**:
Implement property-based tests using `proptest` or `quickcheck` generating arbitrary process names containing spaces, nested brackets, and control characters:
```rust
proptest! {
    #[test]
    fn comm_fuzzing(comm in "\\PC*") {
        let stat = format!("1234 ({comm}) Z 1 0 0 0");
        prop_assert_eq!(parse_pid_status_linux(&stat), Some(ProcStatus::Zombie));
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:07.523Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812207523",
    "title": "Robust Linux `/proc/[pid]/stat` Tokenization via Right-to-Left Delimiter Scanning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox/flox",
    "source_uri": "https://github.com/flox/flox",
    "source_version": "HEAD",
    "content_hash": "d5ba516116716992d8224a2e98866718223dc870988cba355a44811166c2babb"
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
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:07.523Z"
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
  "auth_token": "b1ddabc3096779b73831e889bf2bd48d1fc6bd2d5d01c5679a707a9bfd3f76e1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
