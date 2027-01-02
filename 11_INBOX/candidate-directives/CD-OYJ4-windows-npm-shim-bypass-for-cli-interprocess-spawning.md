# Candidate Directive: [CD-OYJ4] Windows NPM Shim Bypass for CLI Interprocess Spawning

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "53d09fa0",
  "license": "MIT",
  "timestamp": "2027-01-02T08:24:58.576Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `53d09fa0`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:24:58.576Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning a Node.js CLI tool on Windows from a native parent process (such as Rust, Go, or C++), the system MUST NOT directly invoke the npm-generated `.cmd` batch shim (`<tool>.cmd`). The parent process MUST parse the shim's target and invoke `node.exe <target.js>` or the underlying native `.exe` binary directly.

**WHY**:
Windows batch file interpreters (`cmd.exe`) cannot safely handle multiline arguments or control characters passed via standard process execution APIs without severe escaping corruption or silent argument truncation. Passing multi-line prompt buffers or structured payloads to a `.cmd` wrapper fails or results in premature termination. Furthermore, invoking a `.cmd` wrapper spawns an intermediary shell process that breaks job-level signal transmission and process group tracking.

**WHEN TO APPLY**:
Any cross-platform process runner executing CLI tools installed via `npm install -g` or `npx` on Windows hosts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::OnceLock;
use regex::Regex;

pub fn resolve_npm_launcher(path: &Path) -> Vec<String> {
    if !cfg!(windows) {
        return vec![path.display().to_string()];
    }
    
    let is_cmd = path
        .extension()
        .and_then(|e| e.to_str())
        .is_some_and(|e| e.eq_ignore_ascii_case("cmd"));
    if !is_cmd {
        return vec![path.display().to_string()];
    }

    // Read the batch shim with a strict size cap to prevent DOS
    let Ok(bytes) = std::fs::read(path) else {
        return vec![path.display().to_string()];
    };
    if bytes.len() > 64 * 1024 {
        return vec![path.display().to_string()];
    }
    let Ok(text) = std::str::from_utf8(&bytes) else {
        return vec![path.display().to_string()];
    };

    static LAUNCH: OnceLock<Option<Regex>> = OnceLock::new();
    let re = LAUNCH.get_or_init(|| {
        Regex::new(
            r#"(?i)^(?:endLocal & goto #_undefined_# 2>NUL \|\| title %COMSPEC% & "%_prog%"\s+"%dp0%\\(?P<js>[^"%]+\.[cm]?js)"|"%dp0%\\(?P<exe>[^"%]+\.exe)")\s+%\*$"#,
        ).ok()
    });

    let Some(launch_re) = re.as_ref() else {
        return vec![path.display().to_string()];
    };

    for line in text.lines().map(str::trim).filter(|l| !l.is_empty()) {
        if let Some(caps) = launch_re.captures(line) {
            let dir = match path.parent() {
                Some(p) => p,
                None => continue,
            };
            
            if let Some(js_match) = caps.name("js") {
                let target = js_match.as_str().split('\\').fold(dir.to_path_buf(), |p, c| p.join(c));
                if target.is_file() {
                    let local_node = dir.join("node.exe");
                    let node_bin = if local_node.is_file() {
                        local_node.display().to_string()
                    } else {
                        "node".to_string()
                    };
                    return vec![node_bin, target.display().to_string()];
                }
            } else if let Some(exe_match) = caps.name("exe") {
                let target = exe_match.as_str().split('\\').fold(dir.to_path_buf(), |p, c| p.join(c));
                if target.is_file() {
                    return vec![target.display().to_string()];
                }
            }
        }
    }
    vec![path.display().to_string()]
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct invocation of .cmd wrappers with multiline prompt inputs.
// On Windows, std::process::Command spawning a batch script with newlines fails or crashes cmd.exe.
let mut cmd = std::process::Command::new("claude.cmd");
cmd.arg("-p").arg(multiline_prompt_containing_newlines);
cmd.spawn()?; // FAILS: Multi-line argument mangled or rejected by Windows CLI parser.
```

**VERIFICATION METHOD**:
Verify with an automated unit test on Windows asserting that an npm `.cmd` shim pointing to a target JS file returns `["node.exe", "<absolute-path-to-script>.js"]`:
```rust
#[test]
#[cfg(windows)]
fn verify_npm_launcher_resolution() {
    let temp = tempfile::tempdir().unwrap();
    let shim = temp.path().join("tool.cmd");
    let script = temp.path().join("index.js");
    std::fs::write(&script, b"console.log('test');").unwrap();
    let shim_content = format!(
        "@ECHO off\r\n\"%dp0%\\\\node.exe\" \"%dp0%\\\\index.js\" %*\r\nendLocal & goto #_undefined_# 2>NUL || title %COMSPEC% & \"%_prog%\"  \"%dp0%\\index.js\" %*\r\n"
    );
    std::fs::write(&shim, shim_content).unwrap();
    let result = resolve_npm_launcher(&shim);
    assert_eq!(result.len(), 2);
    assert!(result[0].ends_with("node") || result[0].ends_with("node.exe"));
    assert_eq!(PathBuf::from(&result[1]), script);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:24:58.573Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1798878298573",
    "title": "Windows NPM Shim Bypass for CLI Interprocess Spawning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "cea55279bb5b753b04000ca51bf4c36795602354e9278eb76d25acbfcde25882"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:24:58.573Z"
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
  "auth_token": "d0ac94e18321f92300b6256b127873bb42fc9d306b870a06340956c5bae93f43"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
