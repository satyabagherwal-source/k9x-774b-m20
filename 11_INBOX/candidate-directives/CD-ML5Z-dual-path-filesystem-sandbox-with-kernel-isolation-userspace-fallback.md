# Candidate Directive: [CD-ML5Z] Dual-Path Filesystem Sandbox with Kernel Isolation & Userspace Fallback

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:39:01.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:39:01.670Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When virtualizing or proxying remote filesystem access from a privileged daemon into a target container mount namespace, you **MUST** resolve paths using `openat2(2)` with `RESOLVE_IN_ROOT | RESOLVE_NO_MAGICLINKS`, and you **MUST** implement an unprivileged userspace traversal fallback that catches `EACCES` to handle `fs.protected_symlinks` sticky-directory restrictions. You **MUST NOT** resolve paths via `chroot` or raw string concatenation of `/proc/<pid>/root` with user-supplied path strings.

**WHY**:
Privileged daemons running with `hostPID` have `/proc/1/root` mapped to the underlying node's root. Concatenating `/proc/<pid>/root/` with untrusted paths exposes Time-of-Check to Time-of-Use (TOCTOU) directory traversal vulnerabilities via symlink races and magic links (`/proc/self/cwd`, `/proc/<pid>/root`). However, strictly relying on `openat2` fails on Linux kernels where `fs.protected_symlinks=1`: the kernel blocks root-owned processes from traversing symlinks inside sticky, world-writable directories owned by target users (e.g., standard Kubernetes projected volume service account tokens). A dual-path engine guarantees safety without denying access to projected credentials.

**WHEN TO APPLY**:
Apply in any container runtime, system daemon, sidecar injector, or agent proxy operating under `hostPID` or root privileges that opens files on behalf of an untrusted client in another mount namespace.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    fs::File,
    io,
    os::fd::{AsRawFd, BorrowedFd, OwnedFd},
    path::{Path, PathBuf},
    sync::OnceLock,
};
use nix::{
    errno::Errno,
    fcntl::{self, AT_FDCWD, OFlag, OpenHow, ResolveFlag},
    sys::stat::Mode,
};

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResolverMode {
    Kernel,
    Userspace,
}

impl ResolverMode {
    pub fn detect() -> Self {
        static MODE: OnceLock<ResolverMode> = OnceLock::new();
        *MODE.get_or_init(|| {
            let how = OpenHow::new()
                .flags(OFlag::O_PATH | OFlag::O_CLOEXEC)
                .resolve(ResolveFlag::RESOLVE_IN_ROOT | ResolveFlag::RESOLVE_NO_MAGICLINKS);
            match fcntl::openat2(AT_FDCWD, "/", how) {
                Ok(_) => ResolverMode::Kernel,
                Err(_) => ResolverMode::Userspace,
            }
        })
    }

    pub fn open_beneath(
        self,
        dirfd: BorrowedFd<'_>,
        path: &Path,
        flags: OFlag,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:39:01.795Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805541795",
    "title": "Dual-Path Filesystem Sandbox with Kernel Isolation & Userspace Fallback",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co-mirrord-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "04b8713009b86ea4dd9f5f3ba94bcb11105b95c888ea38ea96a082325a3b5043"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:39:01.796Z"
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
  "auth_token": "e0d1020429b422769b0489594ffada38e561d15516873f602278f43975f287b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
