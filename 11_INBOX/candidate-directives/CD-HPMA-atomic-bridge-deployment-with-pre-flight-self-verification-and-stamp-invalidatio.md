# Candidate Directive: [CD-HPMA] Atomic Bridge Deployment with Pre-Flight Self-Verification and Stamp Invalidation

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang-skills-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T10:44:56.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingkongliang-skills-manager-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang-skills-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T10:44:56.970Z`  
> **Learning ID**: `LEARN-EVO-xingkongliang-skills-manager-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When publishing, updating, or bootstrapping external helper binaries or CLI shims from a parent GUI application, the system MUST NOT copy or overwrite the target binary in-place, and MUST NOT rely on filesystem timestamps or exit codes alone. 

The system MUST:
1. Invalidate an external marker/stamp file prior to touching the filesystem.
2. Write the executable payload to a staging sibling file on the same filesystem mount point.
3. Apply executable permissions (`0o755` on Unix).
4. Spawn the staged binary with platform-appropriate GUI flags (e.g., `CREATE_NO_WINDOW` on Windows) and assert complete version string equality via stdout.
5. Execute an atomic rename across the destination target, retrying exclusively on OS sharing violations (Windows error 32).
6. Commit the stamp file only after the rename succeeds.

**WHY**:
In-place binary replacement fails catastrophically on Windows if an agent or background scanner has the binary mapped into memory (`ERROR_ACCESS_DENIED` or `ERROR_SHARING_VIOLATION`). If an installer or parent process crashes mid-write, a zero-byte or partially written binary remains on PATH. 

Subordinate agents executing this corrupt binary will either crash, hang, or invoke incompatible APIs. The stamp file acts as a cryptographic/semantic fence: downstream consumers verify the presence and contents of `.version` before executing the binary.

**WHEN TO APPLY**:
- Desktop frameworks (Tauri, Electron) bundling command-line utilities.
- Self-updating agent runtimes and daemon bridge installers.
- Any process exposing a dynamic binary interface across OS user boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Production Pattern: Rust (Tauri Subprocess Manager)
use anyhow::{bail, Context, Result};
use std::path::{Path, PathBuf};
use std::process::Command;

pub fn publish_bridge_binary(
    source_exe: &Path,
    dest_dir: &Path,
    bin_name: &str,
    expected_version: &str,
) -> Result<PathBuf> {
    let target = dest_dir.join(bin_name);
    let stamp_file = dest_dir.join(".version");
    let staged = dest_dir.join(format!(".{bin_name}.staged"));

    // 1. Fast-Path: Valid stamp and existing binary matches expected version
    if let Ok(stamp) = std::fs::read_to_string(&stamp_file) {
        if stamp.trim() == expected_version && target.is_file() {
            return Ok(target);
        }
    }

    // 2. Invalidate: Remove stamp first to signal distrust to external callers
    let _ = std::fs::remove_file(&stamp_file);

    std::fs::create_dir_all(dest_dir)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T10:44:57.198Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798454697197",
    "title": "Atomic Bridge Deployment with Pre-Flight Self-Verification and Stamp Invalidation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingkongliang-skills-manager-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ccf8deb4b57d0dca524948fb577d8d5fef007b702f813ea78c17006ed270d597"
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
        "Harvested/verified timestamp recorded: 2026-12-28T10:44:57.198Z"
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
  "auth_token": "95969828caf6af5091b3eef639a946af6fa38b105533ad4b518ba45c3c28803e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
