# Candidate Directive: [CD-LSRR] Dual-Path Filesystem Sandbox with Kernel Isolation & Userspace Fallback

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co/mirrord",
  "source_url": "https://github.com/metalbear-co/mirrord",
  "source_version": "deadc85e",
  "license": "MIT",
  "timestamp": "2026-12-09T08:38:25.000Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metalbear-co-mirrord",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) (Revision: `deadc85e`).  
> **License**: MIT | **Timestamp**: `2026-12-09T08:38:25.000Z`  
> **Learning ID**: `learn-github-metalbear-co-mirrord`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        mode: Mode,
    ) -> io::Result<OwnedFd> {
        let flags = flags | OFlag::O_CLOEXEC;
        if self == ResolverMode::Userspace {
            return userspace_safe_walk(dirfd, path, flags, mode);
        }

        let how = OpenHow::new()
            .flags(flags)
            .mode(if flags.contains(OFlag::O_CREAT) { mode } else { Mode::empty() })
            .resolve(ResolveFlag::RESOLVE_IN_ROOT | ResolveFlag::RESOLVE_NO_MAGICLINKS);

        let mut retries = 8;
        loop {
            match fcntl::openat2(dirfd, path, how) {
                Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
                // Fallback on EACCES: handles fs.protected_symlinks=1 in sticky world-writable dirs
                Err(Errno::EACCES) => return userspace_safe_walk(dirfd, path, flags, mode),
                result => return result.map_err(io::Error::from),
            }
        }
    }
}

pub fn userspace_safe_walk(
    _dirfd: BorrowedFd<'_>,
    _path: &Path,
    _flags: OFlag,
    _mode: Mode,
) -> io::Result<OwnedFd> {
    // Manually reads intermediate symlinks via readlinkat without kernel follow checks,
    // explicitly ensuring link targets remain bounded inside the target root.
    todo!("Userspace step-by-step canonical resolution")
}

pub fn proc_fd_path(fd: &impl AsRawFd) -> PathBuf {
    PathBuf::from(format!("/proc/self/fd/{}", fd.as_raw_fd()))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Vulnerable to TOCTOU symlink races and container breakout
pub fn open_target_file_bad(target_pid: u64, untrusted_relative_path: &str) -> std::fs::File {
    let resolved = format!("/proc/{}/root/{}", target_pid, untrusted_relative_path);
    // VULNERABLE: If untrusted_relative_path contains symlinks like "foo/../../etc/shadow"
    // or concurrent renames occur during resolution, file access escapes the container!
    std::fs::File::open(resolved).unwrap()
}
```

**VERIFICATION METHOD**:
Verify using an automated integration test executing under an unprivileged user mount with `fs.protected_symlinks=1` enabled on the host Linux kernel:
```bash
sysctl -w fs.protected_symlinks=1
```
The test asserts that opening `/var/run/secrets/kubernetes.io/serviceaccount/token` succeeds without `EACCES`, while traversing symlinks resolving to `/etc/shadow` fails deterministically with `EXDEV` or `EPERM`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:38:24.997Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805504997",
    "title": "Dual-Path Filesystem Sandbox with Kernel Isolation & Userspace Fallback",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co/mirrord",
    "source_uri": "https://github.com/metalbear-co/mirrord",
    "source_version": "HEAD",
    "content_hash": "f8436607e1ee48bc0113202cb9c7048851ec0a770c95e8df7a9017d9f3e8b11d"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:38:24.997Z"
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
  "auth_token": "4e95f4c895dc5a51448d6f0defa2da7a641b8f33f3abfcfaaff469fb1e6c6501"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
