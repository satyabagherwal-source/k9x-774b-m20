# Candidate Directive: [CD-TLC9] Atomic Path-Traversal-Free State Migration Invariant

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "5ebe5dbf",
  "license": "MIT",
  "timestamp": "2026-12-13T09:47:08.745Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `5ebe5dbf`).  
> **License**: MIT | **Timestamp**: `2026-12-13T09:47:08.745Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Filesystem state directory resolvers and migration routines MUST reject any path segment containing directory traversal components (`..`), prefixes, or absolute paths BEFORE calling filesystem APIs. When migrating legacy state directories across storage volumes, the operation MUST attempt atomic filesystem rename (`rename`) first, fall back to recursive directory copy with strict metadata preservation upon `EXDEV` (cross-device link), and NEVER delete or hide the legacy source until the destination has been completely synchronized.

**WHY**:
Unsanitized state directory parameters can escape application sandboxes via `../../` directory traversal. Furthermore, naive state migration that defaults to deletion or overwrites without validating cross-filesystem link boundaries (`EXDEV`) causes catastrophic data loss if the migration fails mid-stream or if multiple processes run concurrently.

**WHEN TO APPLY**:
Apply in configuration loaders, CLI home-directory migrators, state cache managers, and file-based session stores.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Component, Path, PathBuf};
use anyhow::{bail, Result, Context};

pub fn ensure_safe_state_subdir(subdir: &str) -> Result<()> {
    if subdir.is_empty() {
        bail!("state subdir must not be empty");
    }
    let path = Path::new(subdir);
    if path.is_absolute() {
        bail!("state subdir must not be an absolute path: {subdir}");
    }
    for component in path.components() {
        match component {
            Component::RootDir | Component::Prefix(_) => {
                bail!("state subdir must not contain a root or prefix: {subdir}");
            }
            Component::ParentDir => {
                bail!("state subdir must not contain parent-dir (..) components: {subdir}");
            }
            Component::Normal(_) | Component::CurDir => {}
        }
    }
    Ok(())
}

pub fn migrate_legacy_dir(legacy: &Path, primary: &Path) -> Result<()> {
    if primary.exists() || !legacy.exists() {
        return Ok(());
    }
    if let Some(parent) = primary.parent() {
        std::fs::create_dir_all(parent)
            .with_context(|| format!("failed creating parent {}", parent.display()))?;
    }
    
    // Attempt atomic move first (same filesystem)
    if std::fs::rename(legacy, primary).is_ok() {
        return Ok(());
    }

    // Fall back to safe deep copy without deleting legacy tree on failure
    copy_dir_recursive(legacy, primary)
        .with_context(|| format!("cross-device copy failed: {} -> {}", legacy.display(), primary.display()))?;
    
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blind path join and destructive remove_dir_all
pub fn unsafe_resolve_and_move(base: &Path, untrusted_sub: &str, legacy_base: &Path) {
    // BUG: Path traversal vulnerability: "../../etc/shadow" escapes base
    let target = base.join(untrusted_sub);
    let legacy = legacy_base.join(untrusted_sub);
    
    // BUG: If rename fails (e.g. across mount points), data is deleted or leaves corrupted target
    if std::fs::rename(&legacy, &target).is_err() {
        std::fs::remove_dir_all(&target).unwrap(); // Destructive race
    }
}
```

**VERIFICATION METHOD**:
Fuzz test passing path strings with variations of `../`, `..\\`, `C:\`, `/etc`, and null bytes through `ensure_safe_state_subdir` asserting that every malicious input yields an `Err`. Run migration tests against mock mount points (tmpfs) asserting legacy data persistence upon injected copy errors.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:47:08.744Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155228744",
    "title": "Atomic Path-Traversal-Free State Migration Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "5236ed0e0fe1eb6c0a70e5a1f16b024e5c9ac327d39335e0ac85d9f6dd030ee3"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:47:08.745Z"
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
  "auth_token": "a188907ebc2d24b70edbb55b4bc3c27acf75002886e0fd7b4d15ee390b58aa83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
