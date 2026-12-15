# Candidate Directive: [CD-3C31] POSIX Open File Descriptor (OFD) Locking over Standard Process-Wide Locks

<!-- PROVENANCE_START
{
  "source_repository": "etcd-io/etcd",
  "source_url": "https://github.com/etcd-io/etcd",
  "source_version": "7f541681",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T03:54:08.749Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-etcd-io-etcd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [etcd-io/etcd](https://github.com/etcd-io/etcd) (Revision: `7f541681`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T03:54:08.749Z`  
> **Learning ID**: `learn-github-etcd-io-etcd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: When implementing inter-process exclusion on Unix-like host operating systems for durable storage engines, you MUST prioritize Linux Open File Descriptor (`F_OFD_SETLK`) locks over classic POSIX `fcntl` locks (`F_SETLK`) and BSD `flock(2)`. You MUST NOT use POSIX `fcntl` locks if your runtime can close an arbitrary file descriptor pointing to the same underlying inode.

**WHY**: Classic POSIX `fcntl` locks are associated with the `[PID, inode]` tuple rather than the open file description. If any thread or goroutine in the process opens the locked file (or a library opens it internally) and subsequently calls `close()`, the kernel silently drops ALL locks held by the process on that inode. Furthermore, standard BSD `flock` fails with `EBADF` on certain network-mounted filesystems (e.g., NFS), whereas OFD locks preserve the file-description binding across child processes and threads without catastrophic silent unlocks upon incidental file closure.

**WHEN TO APPLY**: Any distributed database engine, transaction coordinator, or storage daemon written in Go, C, or Rust managing local data directories and WAL logs where multiple file descriptors may access the same data paths concurrently.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from client/pkg/fileutil/lock_linux.go
package fileutil

import (
	"errors"
	"fmt"
	"io"
	"os"
	"syscall"

	"golang.org/x/sys/unix"
)

var (
	wrlck = syscall.Flock_t{
		Type:   syscall.F_WRLCK,
		Whence: int16(io.SeekStart),
		Start:  0,
		Len:    0,
	}

	linuxTryLockFile = flockTryLockFile
	linuxLockFile    = flockLockFile
)

func init() {
	// Probe host kernel support for Open File Descriptor (OFD) locking
	getlk := syscall.Flock_t{Type: syscall.F_RDLCK}
	if err := syscall.FcntlFlock(0, unix.F_OFD_GETLK, &getlk); err == nil {
		linuxTryLockFile = ofdTryLockFile
		linuxLockFile = ofdLockFile
	}
}

func ofdTryLockFile(path string, flag int, perm os.FileMode) (*LockedFile, error) {
	f, err := os.OpenFile(path, flag, perm)
	if err != nil {
		return nil, fmt.Errorf("ofdTryLockFile failed to open %q (%w)", path, err)
	}

	flock := wrlck
	// F_OFD_SETLK applies lock directly to open file description
	if err = syscall.FcntlFlock(f.Fd(), unix.F_OFD_SETLK, &flock); err != nil {
		f.Close()
		if errors.Is(err, syscall.EWOULDBLOCK) {
			err = ErrLocked
		}
		return nil, err
	}
	return &LockedFile{f}, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER rely on classic POSIX fcntl F_SETLK in multi-threaded runtimes.
func unsafePosixLock(fd uintptr) error {
	flock := syscall.Flock_t{Type: syscall.F_WRLCK, Whence: int16(io.SeekStart)}
	// DANGER: If another goroutine opens the same file and closes it,
	// the kernel drops THIS lock immediately without notifying the holder!
	return syscall.FcntlFlock(fd, syscall.F_SETLK, &flock)
}
```

**VERIFICATION METHOD**: Execute concurrent execution tests: Open file `A` and acquire lock. Open file `A` on a separate file descriptor `B` within the same process and call `close(B)`. Attempt to acquire lock on file `A` from an external subprocess. The subprocess MUST receive `EWOULDBLOCK`/`EAGAIN`. If the subprocess succeeds in locking, the lock was dropped erroneously.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T03:54:08.747Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797306848747",
    "title": "POSIX Open File Descriptor (OFD) Locking over Standard Process-Wide Locks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "etcd-io/etcd",
    "source_uri": "https://github.com/etcd-io/etcd",
    "source_version": "HEAD",
    "content_hash": "b58d7e0c68686a03313d6e727718080306d786a5cfb6f9e2d0a6bae3a514c7fa"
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
        "Harvested/verified timestamp recorded: 2026-12-15T03:54:08.747Z"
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
  "auth_token": "351ba3a1533ac7e113978d043ddd2d4698e4e14634421642c652e3315670f196"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
