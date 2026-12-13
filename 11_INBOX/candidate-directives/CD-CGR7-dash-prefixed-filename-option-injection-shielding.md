# Candidate Directive: [CD-CGR7] Dash-Prefixed Filename Option-Injection Shielding

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp/fd",
  "source_url": "https://github.com/sharkdp/fd",
  "source_version": "d5e53849",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T09:33:49.651Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sharkdp-fd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp/fd](https://github.com/sharkdp/fd) (Revision: `d5e53849`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T09:33:49.651Z`  
> **Learning ID**: `learn-github-sharkdp-fd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When piping dynamically discovered filesystem paths into downstream commands, command templates, or sub-processes, paths situated in the current working directory that begin with an ASCII dash (`-`) MUST NOT be stripped of their explicit `./` prefix under any transformation, formatting placeholder, or extension manipulation.

**WHY**:
CLI commands parse arguments starting with `-` or `--` as flags/options rather than positional operands. If a file is named `-rf` or `--delete`, stripping `./` transforms `./-rf` into `-rf`. When passed to commands like `rm`, `convert`, or `chown`, the filename is interpreted as a command-line switch, enabling arbitrary option injection, unintended data destruction, or privilege elevation triggered by untrusted filesystem entries.

**WHEN TO APPLY**:
Apply in any filesystem traversal engine, batch processing worker, shell formatter, or CLI wrapper that handles filenames and executes downstream commands (Rust, Go, C++, Python, Shell).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};

/// Inspects the first encoded byte of an OsStr to detect leading hyphens 
/// without allocating or performing lossy UTF-8 conversion.
#[inline]
pub fn starts_with_dash(path: &Path) -> bool {
    path.as_os_str().as_encoded_bytes().first() == Some(&b'-')
}

/// Normalizes a path by stripping './' unless the stripped result starts with a dash,
/// in which case the safe './' prefix is strictly preserved.
pub fn sanitize_path_for_execution(path: &Path, strip_cwd_prefix: bool) -> PathBuf {
    if !strip_cwd_prefix {
        return path.to_path_buf();
    }
    
    // Attempt to strip the current directory prefix "."
    match path.strip_prefix(".") {
        Ok(stripped) => {
            if starts_with_dash(stripped) {
                // Invariant: Path starts with '-', retain safe './' prefix
                Path::new(".").join(stripped)
            } else {
                stripped.to_path_buf()
            }
        }
        Err(_) => path.to_path_buf(),
    }
}

/// Extension stripper that preserves the dash-shielding invariant.
pub fn remove_extension_safe(path: &Path) -> PathBuf {
    let mut result = path.to_path_buf();
    result.set_extension("");
    // If set_extension strips out to a bare dash, or if input had ./ and starts with -,
    // ensure representation remains safe for process exec arguments.
    if starts_with_dash(&result) && !path.starts_with(".") {
        PathBuf::from(".").join(result)
    } else {
        result
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly stripping prefixes or stripping extensions without
// verifying if the resulting base component becomes an option flag!
pub fn unsafe_strip_path(path: &Path) -> PathBuf {
    // VIOLATION: Path "./-rf.jpg" becomes "-rf" when stripping prefix and extension.
    // Downstream process executes: rm -rf instead of rm ./-rf
    let stripped = path.strip_prefix("./").unwrap_or(path);
    let stem = stripped.file_stem().unwrap_or(stripped.as_os_str());
    PathBuf::from(stem)
}
```

**VERIFICATION METHOD**:
Enforce compliance via unit tests testing hyphenated permutations across all token templates:
```rust
#[test]
fn test_dash_prefixed_argument_safety() {
    let malicious_files = &["-rf", "-h", "--all", "-oOutput.txt"];
    for file in malicious_files {
        let p = Path::new(".").join(file);
        let safe = sanitize_path_for_execution(&p, true);
        assert!(
            safe.to_str().unwrap().starts_with("./-"),
            "Security vulnerability: Path {:?} was stripped to option {:?}",
            p, safe
        );
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:33:49.649Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154429649",
    "title": "Dash-Prefixed Filename Option-Injection Shielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp/fd",
    "source_uri": "https://github.com/sharkdp/fd",
    "source_version": "HEAD",
    "content_hash": "4ae7123f9b0da23d2baba43ac16f260dbd666d21029fd7922a501ed5b94553b9"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:33:49.649Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "08cb05597073b92b4fa208d178eca832450d3adae83dbe6f66a4d74f3fbd8f3e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
