# Candidate Directive: [CD-9YQU] Invariant Preservation of Non-Unicode File Paths Across Network/IPC Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T17:22:07.616Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T17:22:07.616Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
File system and Git repository traversal subsystems MUST preserve raw, un-decoded byte representations (`&[u8]`, `OsStr`) across all filtering, matching, and serialization boundaries. Implementations MUST NOT apply lossy UTF-8 conversions (`to_string_lossy()`, `String::from_utf8_lossy()`) prior to path matching, filtering, or JSON transport. Non-UTF-8 paths MUST serialize via dual-mode tagged/untagged schemas and only fall back to ASCII byte escaping at terminal rendering boundaries.

**WHY**:
Git treats pathnames as arbitrary byte sequences separated by `0x2F` (`/`), with no guaranteed character encoding. Converting raw Git path bytes to UTF-8 lossily transforms invalid byte sequences into Unicode Replacement Characters (`U+FFFD`, `\u{FFFD}`). If a workspace contains multiple non-UTF-8 filenames or files with literal `\u{FFFD}` in their names:
1. Lossy conversions cause path aliasing where different files collapse into the same string identifier.
2. Path filtering rules (e.g., matching root path prefixes) fail or match wrong directories because byte comparisons diverge from string character comparisons.
3. IPC/MCP deserializers choke with deserialization errors or silently drop files from search indices, blinding AI agents to repository content.

**WHEN TO APPLY**:
Apply in any tool, agent adapter, or engine that queries Git object stores, file system walkers, or OS kernel APIs across POSIX and Windows platforms.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Rust: Engine API serialization preserving native byte paths across JSON/IPC
use serde::{Deserialize, Deserializer, Serialize, Serializer};
use std::{
    ffi::{OsStr, OsString},
    path::{Path, PathBuf},
};

pub mod native_path {
    use super::*;

    pub fn serialize<S: Serializer>(path: &Path, serializer: S) -> Result<S::Ok, S::Error> {
        match path.to_str() {
            Some(valid_utf8) => valid_utf8.serialize(serializer),
            // On non-UTF8 paths, serialize raw OS representation (byte array or platform-tagged)
            None => path.as_os_str().serialize(serializer),
        }
    }

    pub fn deserialize<'de, D: Deserializer<'de>>(deserializer: D) -> Result<PathBuf, D::Error> {
        #[derive(Deserialize)]
        #[serde(untagged)]
        enum EncodedPath {
            Text(String),
            Native(OsString),
        }
        Ok(match EncodedPath::deserialize(deserializer)? {
            EncodedPath::Text(text) => PathBuf::from(text),
            EncodedPath::Native(native) => PathBuf::from(native),
        })
    }
}

// Byte-accurate prefix matching on Git tree paths without lossy UTF-8 aliasing:
pub fn matches_git_root(name: &[u8], prefix: &Path) -> bool {
    let mut parts = name.split(|&byte| byte == b'/');

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T17:22:07.780Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797614527780",
    "title": "Invariant Preservation of Non-Unicode File Paths Across Network/IPC Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai-zvec-grep-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "74e5ac9437430f021a1904ab3e1e066e32af1b05e01cc234256c1ec3be608340"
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
        "Harvested/verified timestamp recorded: 2026-12-18T17:22:07.781Z"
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
  "auth_token": "324a1880cf7efbf7cc3749d9b54a4a2122e3233dd58ebac1040e91acc8896fa1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
