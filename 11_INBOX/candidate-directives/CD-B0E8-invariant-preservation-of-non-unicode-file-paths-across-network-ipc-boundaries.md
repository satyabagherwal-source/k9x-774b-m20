# Candidate Directive: [CD-B0E8] Invariant Preservation of Non-Unicode File Paths Across Network/IPC Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "de5d591b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:07:22.304Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `de5d591b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:07:22.304Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    prefix
        .iter()
        .all(|part| parts.next() == Some(part.as_encoded_bytes()))
}

// Safe heading escape for terminal rendering:
#[must_use]
pub fn safe_path_heading(path: &Path, is_git_revision: bool) -> String {
    if !is_git_revision {
        return path.display().to_string();
    }
    match path.to_str() {
        // Reserve quote prefix for escaped paths to prevent collision with literal names
        Some(text) if !text.starts_with('"') => text.to_owned(),
        _ => format!("\"{}\"", path.as_os_str().as_encoded_bytes().escape_ascii()),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do this: lossy conversions alias invalid bytes to U+FFFD and break path existence proofs
fn find_git_file_bad(name: &[u8], search_root: &Path) -> Option<PathBuf> {
    // BUG: Lossy conversion converts [0x66, 0xff] to "f\u{FFFD}"
    let lossy_str = String::from_utf8_lossy(name);
    let path = PathBuf::from(lossy_str.into_owned());
    
    // BUG: String starts_with evaluates Unicode characters, not raw byte boundaries
    if path.starts_with(search_root) {
        Some(path) // Downstream file system access fails; breaks git blob lookup!
    } else {
        None
    }
}
```

**VERIFICATION METHOD**:
Run automated property test on Unix with non-UTF-8 byte sequences:
```rust
#[cfg(unix)]
#[test]
fn test_non_utf8_path_identity_and_escaping() {
    use std::{ffi::OsStr, os::unix::ffi::OsStrExt};
    let raw_bytes = b"dir/\xff\xfe/file-\x80.rs";
    let raw_path = Path::new(OsStr::from_bytes(raw_bytes));
    
    // Test serde roundtrip
    let json = serde_json::to_string(&raw_path.as_os_str()).unwrap();
    let deserialized: std::ffi::OsString = serde_json::from_str(&json).unwrap();
    assert_eq!(deserialized.as_bytes(), raw_bytes);
    
    // Verify disambiguation between literal escaped string and raw byte escape
    let heading = safe_path_heading(raw_path, true);
    assert!(heading.starts_with('"') && heading.ends_with('"'));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:07:22.302Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502042302",
    "title": "Invariant Preservation of Non-Unicode File Paths Across Network/IPC Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "d47f19b71082cfeacd0ccfb1d54e692090f06411ac41e47509d25c2e8fb398f3"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:07:22.302Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "89f6356e577e70bdf3be7fa89c5d0a0106958edc90305e1f6b02c5161ba8fa51"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
