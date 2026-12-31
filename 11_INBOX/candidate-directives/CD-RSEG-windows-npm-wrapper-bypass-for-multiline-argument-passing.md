# Candidate Directive: [CD-RSEG] Windows npm Wrapper Bypass for Multiline Argument Passing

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
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
On Windows platforms, when invoking executable commands installed via Node.js/npm (which are generated as `cmd-shim` `.cmd` batch scripts), the process orchestrator MUST NOT invoke the `.cmd` wrapper when arguments may contain newline characters (`\n` or `\r\n`). Instead, the runtime MUST parse the `.cmd` launcher, verify that it matches standard npm boilerplate, extract the target underlying JS file or direct native `.exe`, and spawn `node.exe <target.js>` or `<target.exe>` directly.

**WHY**:
The Windows Command Processor (`cmd.exe`) and the Windows argument quoting conventions in the C runtime (`CommandLineToArgvW`) cannot serialize or deserialize multiline string arguments safely across `.bat` / `.cmd` boundaries. Standard Rust `std::process::Command` will fail or strip newlines when passing arguments containing line breaks to batch files. Prompts, LLM instruction blocks, and git commits containing newlines will be truncated or rejected with syntax errors if routed through `bin.cmd`.

**WHEN TO APPLY**:
Subprocess execution layers on Windows that orchestrate command-line tools installed via npm/yarn/pnpm (e.g., Claude Code CLI, Gemini CLI, Grok CLI, OpenCode).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::OnceLock;
use regex::Regex;

const NPM_SHIM_LINES: &[&str] = &[
    "@ECHO off",
    "GOTO start",
    ":find_dp0",
    "SET dp0=%~dp0",
    "EXIT /b",
    ":start",
    "SETLOCAL",
    "CALL :find_dp0",
    "IF EXIST \"%dp0%\\node.exe\" (",
    "SET \"_prog=%dp0%\\node.exe\"",
    ") ELSE (",
    "SET \"_prog=node\"",
    "SET PATHEXT=%PATHEXT:;.JS;=%",
    ")",
];

pub fn resolve_direct_launcher(path: &Path) -> Vec<String> {
    if !cfg!(windows) {
        return vec![path.display().to_string()];
    }
    npm_launch(path).unwrap_or_else(|| vec![path.display().to_string()])
}

fn npm_launch(path: &Path) -> Option<Vec<String>> {
    static LAUNCH_RE: OnceLock<Option<Regex>> = OnceLock::new();
    let is_cmd = path
        .extension()
        .and_then(|e| e.to_str())
        .is_some_and(|e| e.eq_ignore_ascii_case("cmd"));
    if !is_cmd {
        return None;
    }
    let text = std::fs::read_to_string(path).ok()?;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:51:49.768Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1798707109768",
    "title": "Windows npm Wrapper Bypass for Multiline Argument Passing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman-sleepytoken-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0cb510fa8f69c8eb6186918dc5d3b7fe90b225bf991b2d415a4653d9e45748f0"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-31T08:51:49.768Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
    "Conflict with RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
  ],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "dc6c17602a78f35da643300bdedf88b3fd235c9e5bad140101095dda017c3509"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
