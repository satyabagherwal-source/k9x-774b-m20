# Candidate Directive: [CD-CL5O] Dash-Prefixed Filename Option-Injection Shielding

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp-fd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:33:55.166Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sharkdp-fd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp-fd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:33:55.166Z`  
> **Learning ID**: `LEARN-EVO-sharkdp-fd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:33:55.351Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154435351",
    "title": "Dash-Prefixed Filename Option-Injection Shielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp-fd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "724e80614456831e3af55812bc9d775feee9b7198888fe9d1091aeddf5e628bf"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:33:55.352Z"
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
  "auth_token": "ce99663f24fefecb7590660d288db86b86ecc82224ca162b778984285f0b10f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
