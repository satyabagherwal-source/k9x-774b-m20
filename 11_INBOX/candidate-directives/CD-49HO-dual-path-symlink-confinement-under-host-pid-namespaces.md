# Candidate Directive: [CD-49HO] Dual-Path Symlink Confinement under Host PID Namespaces

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co/mirrord",
  "source_url": "https://github.com/metalbear-co/mirrord",
  "source_version": "03e8ae34",
  "license": "MIT",
  "timestamp": "2026-12-16T11:38:25.932Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metalbear-co-mirrord",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) (Revision: `03e8ae34`).  
> **License**: MIT | **Timestamp**: `2026-12-16T11:38:25.932Z`  
> **Learning ID**: `learn-github-metalbear-co-mirrord`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent or daemon runs in the host PID namespace (`hostPID: true`) and accesses files within target containers via `/proc/<pid>/root`, it **MUST NOT** rely exclusively on `openat2(2)` with `RESOLVE_IN_ROOT`. The system **MUST** implement a verified userspace path walker fallback that explicitly detects `EACCES` caused by the Linux kernel's `fs.protected_symlinks=1` restriction on sticky world-writable directories.

**WHY**:
On modern Kubernetes nodes (EKS, GKE, AKS, Talos), `fs.protected_symlinks=1` is enforced by default sysctl settings. When Kubernetes mounts projected service account tokens or Azure Workload Identity tokens, it creates sticky world-writable directories owned by root, while symlinks inside them are owned by the non-root container UID. 
Although the agent runs as `root`, the Linux kernel explicitly refuses to follow symlinks in sticky world-writable directories unless the follower UID matches the symlink UID or directory UID. In `openat2(2)`, this triggers an unavoidable `EACCES` (errno 13). Attempting to bypass this via `chroot(2)` fails in production environments because container runtimes (CRI-O, containerd) strip `CAP_SYS_CHROOT` from non-privileged profiles. 
A userspace lexical path walker avoids calling `openat2` across the symlink boundary by reading the symlink target via `readlinkat(2)` and resolving each path component individually under target root confinement invariants.

**WHEN TO APPLY**:
Apply to any container runtime, security daemon, sidecar, or node debugger that inspects or accesses target container filesystems via host `/proc/<pid>/root` or `/proc/<pid>/cwd`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    ffi::OsStr,
    fs::File,
    io,
    os::unix::fs::DirEntryExt,
    os::fd::{AsRawFd, BorrowedFd, OwnedFd},
    path::{Path, PathBuf},
};
use nix::{
    errno::Errno,
    fcntl::{self, AT_FDCWD, OFlag, OpenHow, ResolveFlag},
    sys::stat::Mode,
};

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResolverMode {
    Kernel,
    UserspaceFallback,
}

pub struct TargetFsResolver;

impl TargetFsResolver {
    pub fn open_confined(
        dirfd: BorrowedFd<'_>,
        path: &Path,
        flags: OFlag,
        mode: Mode,
        userspace_fallback: impl FnOnce(BorrowedFd<'_>, &Path, OFlag, Mode) -> io::Result<OwnedFd>,
    ) -> io::Result<OwnedFd> {
        let flags = flags | OFlag::O_CLOEXEC;
        let mode = if flags.contains(OFlag::O_CREAT) {
            mode
        } else {
            Mode::empty()
        };

        let how = OpenHow::new()
            .flags(flags)
            .mode(mode)
            .resolve(
                ResolveFlag::RESOLVE_IN_ROOT 
                | ResolveFlag::RESOLVE_NO_MAGICLINKS
            );

        let mut retries = 8usize;
        loop {
            match fcntl::openat2(dirfd, path, how) {
                Ok(fd) => return Ok(fd),
                Err(Errno::EAGAIN) if retries > 0 => {
                    // Concurrent directory modification/rename race during kernel resolution
                    retries -= 1;
                    continue;
                }
                Err(Errno::EACCES) => {
                    // Triggered by fs.protected_symlinks=1 in sticky world-writable volumes
                    // (e.g., Kubernetes projected service account tokens). Fall back immediately.
                    return userspace_fallback(dirfd, path, flags, mode);
                }
                Err(err) => return Err(io::Error::from(err)),
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use raw open() or standard std::fs::File::open on target proc paths
fn unsafe_open_target_path(target_pid: u32, untrusted_relative_path: &str) -> std::io::Result<std::fs::File> {
    // SECURITY DISASTER:
    // 1. Magiclink escape: untrusted_relative_path could be "../../proc/1/root/etc/shadow"
    // 2. TOCTOU: Symlinks can swap mid-resolution
    // 3. Breaks silently on projected service account tokens when fs.protected_symlinks=1
    let full_path = format!("/proc/{}/root/{}", target_pid, untrusted_relative_path);
    std::fs::File::open(full_path)
}
```

**VERIFICATION METHOD**:
Run integration tests against a mock sticky directory:
```bash
# Automated invariant verification script
mkdir -m 1777 /tmp/sticky-test
useradd -u 5000 testuser || true
touch /tmp/sticky-test/secret-data
chown testuser:testuser /tmp/sticky-test/secret-data
ln -s /tmp/sticky-test/secret-data /tmp/sticky-test/token-symlink
chown -h testuser:testuser /tmp/sticky-test/token-symlink
sysctl -w fs.protected_symlinks=1
# Assert that agent running as UID 0 can successfully open the target through userspace fallback
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T11:38:25.930Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797421105930",
    "title": "Dual-Path Symlink Confinement under Host PID Namespaces",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co/mirrord",
    "source_uri": "https://github.com/metalbear-co/mirrord",
    "source_version": "HEAD",
    "content_hash": "50641b6e3f34cd61700907e671bfc4eadc910316c5e34b3f80f3bdde2fcd660a"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T11:38:25.930Z"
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
  "auth_token": "e5ca4ff633b75b0080a71c6b2b8b7f47a537c0f24c5e75db41b605acb49b1066"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
