# Candidate Directive: [CD-CGR8] Lossless Verbatim Windows Path Deconstruction

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp/fd",
  "source_url": "https://github.com/sharkdp/fd",
  "source_version": "d5e53849",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T09:33:49.652Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sharkdp-fd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp/fd](https://github.com/sharkdp/fd) (Revision: `d5e53849`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T09:33:49.652Z`  
> **Learning ID**: `learn-github-sharkdp-fd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When stripping Windows verbatim path prefixes (`\\?\` or `\\?\UNC\`), software MUST deconstruct the path using structured components (`Component::Prefix`) and rebuild it via byte/OsString primitives. Software MUST NOT execute string-based trimming or lossy conversions (`to_string_lossy()`, `strip_prefix(r"\\?\")`).

**WHY**:
Windows verbatim paths exist to bypass `MAX_PATH` (260 character) limits and permit raw access to filesystems. Naive string stripping of `\\?\` breaks UNC network paths (`\\?\UNC\server\share` converted into `UNC\server\share` instead of `\\server\share`), creating invalid relative paths. Furthermore, Windows filenames are arbitrary 16-bit sequences that may contain unpaired UTF-16 surrogates. Converting them through UTF-8 lossy APIs permanently corrupts the file path into `U+FFFD`, causing downstream I/O failures.

**WHEN TO APPLY**:
All Windows-targeted systems software and path-normalization libraries dealing with extended-length paths, registry paths, or device namespace paths.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[cfg(windows)]
pub fn strip_verbatim_prefix_lossless(path: &std::path::Path) -> std::path::PathBuf {
    use std::ffi::OsString;
    use std::path::{Component, Path, PathBuf, Prefix};

    let mut components = path.components();
    let Some(Component::Prefix(prefix)) = components.next() else {
        return path.to_path_buf();
    };

    let has_root = matches!(components.clone().next(), Some(Component::RootDir));
    let mut base = OsString::new();

    match prefix.kind() {
        Prefix::VerbatimDisk(drive) => {
            base.push(format!("{}:", drive as char));
            if has_root {
                base.push(r"\");
            }
        }
        Prefix::VerbatimUNC(server, share) => {
            base.push(r"\\");
            base.push(server);
            base.push(r"\");
            base.push(share);
            if has_root {
                base.push(r"\");
            }
        }
        // Device paths like \\?\Volume{GUID}\ or \\.\COM1 cannot be safely rewritten
        _ => return path.to_path_buf(),
    }

    if has_root {
        let _ = components.next();
    }

    if components.as_path().is_empty() {
        return PathBuf::from(base);
    }
    Path::new(&base).join(components)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: String-level trimming of Windows path prefixes
pub fn unsafe_strip_verbatim(path: &std::path::Path) -> std::path::PathBuf {
    // VIOLATION 1: Corrupts unpaired UTF-16 surrogates permanently via lossy UTF-8
    let s = path.to_string_lossy();
    // VIOLATION 2: Turns \\?\UNC\server\share into UNC\server\share (broken relative path)
    if let Some(stripped) = s.strip_prefix(r"\\?\") {
        return std::path::PathBuf::from(stripped);
    }
    path.to_path_buf()
}
```

**VERIFICATION METHOD**:
Implement property and surrogate tests on Windows targets verifying UNC integrity and surrogate preservation:
```rust
#[test]
#[cfg(windows)]
fn verify_verbatim_unc_and_surrogate_preservation() {
    use std::ffi::OsString;
    use std::os::windows::ffi::OsStringExt;
    use std::path::{Path, PathBuf};

    // Verify UNC deconstruction maintains absolute double backslash
    let unc = Path::new(r"\\?\UNC\corp\files\doc.txt");
    assert_eq!(strip_verbatim_prefix_lossless(unc), Path::new(r"\\corp\files\doc.txt"));

    // Verify invalid UTF-8 (unpaired surrogate 0xD800) survives prefix removal
    let mut wide: Vec<u16> = r"\\?\C:\data\".encode_utf16().collect();
    wide.push(0xD800); // Lone surrogate
    let non_utf8_path = PathBuf::from(OsString::from_wide(&wide));
    
    let stripped = strip_verbatim_prefix_lossless(&non_utf8_path);
    assert!(!stripped.starts_with(r"\\?\"));
    assert_eq!(stripped.as_os_str().encode_wide().last().unwrap(), 0xD800);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:33:49.651Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154429651",
    "title": "Lossless Verbatim Windows Path Deconstruction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp/fd",
    "source_uri": "https://github.com/sharkdp/fd",
    "source_version": "HEAD",
    "content_hash": "c230a149d6fd2aacfa9faa685b946bd7a52d35451a3bbfea457a1992c17d4e3b"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:33:49.651Z"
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
  "auth_token": "3c40df516370198cea3591b27f6570f64a865f83102f8a01233204069a11f553"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
