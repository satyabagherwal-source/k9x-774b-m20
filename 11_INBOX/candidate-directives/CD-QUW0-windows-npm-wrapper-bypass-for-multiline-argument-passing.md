# Candidate Directive: [CD-QUW0] Windows npm Wrapper Bypass for Multiline Argument Passing

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "ede4a956",
  "license": "MIT",
  "timestamp": "2026-12-31T08:51:06.336Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `ede4a956`).  
> **License**: MIT | **Timestamp**: `2026-12-31T08:51:06.336Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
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
    let launch = LAUNCH_RE
        .get_or_init(|| {
            Regex::new(
                r#"(?i)^(?:endLocal & goto #_undefined_# 2>NUL \|\| title %COMSPEC% & "%_prog%"\s+"%dp0%\\(?P<js>[^"%]+\.[cm]?js)"|"%dp0%\\(?P<exe>[^"%]+\.exe)")\s+%\*$"#,
            ).ok()
        })
        .as_ref()?;

    let mut found = None;
    for line in text.lines().map(str::trim).filter(|l| !l.is_empty()) {
        if let Some(caps) = launch.captures(line) {
            if found.is_some() {
                return None; // Non-standard or multi-command script
            }
            let script = caps.name("js");
            found = Some((script.is_some(), script.or(caps.name("exe"))?.as_str().to_string()));
        } else if !NPM_SHIM_LINES.iter().any(|t| t.eq_ignore_ascii_case(line)) {
            return None; // Tampered or custom batch script
        }
    }

    let (is_script, rel) = found?;
    let dir = path.parent()?;
    let target = rel
        .split('\\')
        .filter(|part| !part.is_empty())
        .fold(dir.to_path_buf(), |p, part| p.join(part));

    if !target.is_file() {
        return None;
    }
    if !is_script {
        return Some(vec![target.display().to_string()]);
    }

    let local_node = dir.join("node.exe");
    let node_bin = if local_node.is_file() {
        local_node
    } else {
        PathBuf::from("node")
    };

    Some(vec![node_bin.display().to_string(), target.display().to_string()])
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly spawning CLI binary on Windows via PATH resolution
pub fn execute_agent_prompt(binary: &Path, prompt_with_newlines: &str) {
    // DEFECT: If binary resolves to `claude.cmd`, Windows cmd.exe fails to parse
    // arguments containing newlines; the command crashes or strips subsequent lines.
    std::process::Command::new(binary)
        .arg("-p")
        .arg(prompt_with_newlines)
        .spawn()
        .unwrap();
}
```

**VERIFICATION METHOD**:
Provide a test harness on Windows that writes an npm `.cmd` wrapper around a Node.js fixture script. Call `resolve_direct_launcher`, and invoke the resulting command vector with a multiline string: `"line 1\nline 2\nline 3"`. Assert that stdout receives all 3 distinct lines intact without `cmd.exe` parser termination.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:51:06.336Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1798707066336",
    "title": "Windows npm Wrapper Bypass for Multiline Argument Passing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "028e1402259cc9d09a547f218ffa3ce51f5776fb92d5af0d876a3cdf5ebb8982"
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
  "auth_token": "d328e26b0f13a7ad1630936203389ff2b8e68dc41fcfebbbd72d126c6c12da3f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
