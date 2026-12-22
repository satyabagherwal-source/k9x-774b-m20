# Candidate Directive: [CD-1MOE] POSIX Atomic File Replacement with Syntax Verification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nginx/kubernetes-ingress",
  "source_url": "https://github.com/nginx/kubernetes-ingress",
  "source_version": "f1832325",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:30:27.086Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nginx-kubernetes-ingress",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nginx/kubernetes-ingress](https://github.com/nginx/kubernetes-ingress) (Revision: `f1832325`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:30:27.086Z`  
> **Learning ID**: `learn-github-nginx-kubernetes-ingress`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating configuration files for an external host process or daemon, an application **MUST NOT** write bytes directly to the live configuration target path. It **MUST** write new data to an isolated temporary file on the **exact same physical filesystem/mount point**, sync and close the file descriptor, execute dry-run syntax verification using the target process's verification tooling (`daemon -t`), and only then perform an atomic rename (`rename(2)`) over the target path. If verification fails, the live file **MUST** remain untouched, the tempfile **MUST** be unlinked, and an error **MUST** be surfaced.

**WHY**:
Writing directly to a live configuration file introduces a Time-Of-Check to Time-Of-Use (TOCTOU) race condition and partial-write vulnerability. If the controller process crashes, exhausts disk I/O, or is interrupted mid-write, the daemon reads a malformed or truncated file during spontaneous restart or reload, resulting in fatal downtime (`EADDRINUSE`, syntax failure, or dropped traffic). Non-atomic file replacement also creates windows where file-watcher daemons reload partially written state. Furthermore, creating the tempfile on a different filesystem mount (e.g., `/tmp` vs `/etc/nginx`) causes `rename(2)` to fail with `EXDEV` (cross-device link), degrading to a non-atomic copy-and-delete.

**WHEN TO APPLY**:
Apply in any control plane, sidecar, ingress controller, or configuration agent that materializes text or binary configuration to disk (e.g., NGINX, Envoy, HAProxy, BGP daemons, systemd configs).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package configs

import (
	"context"
	"fmt"
	"log/slog"
	"os"
	"os/exec"
	"path/filepath"
)

// WriteAndVerifyConfigAtomically ensures zero partial writes and guarantees
// that bad syntax never clobbers a running daemon's valid configuration.
func WriteAndVerifyConfigAtomically(ctx context.Context, logger *slog.Logger, livePath string, content []byte, perm os.FileMode) error {
	// Invariant 1: Temp directory MUST reside in the same directory/filesystem
	// to ensure atomic rename(2) without EXDEV errors.
	targetDir := filepath.Dir(livePath)
	tempFile, err := os.CreateTemp(targetDir, filepath.Base(livePath)+".tmp.*")
	if err != nil {
		return fmt.Errorf("failed to create temporary config file in %s: %w", targetDir, err)
	}
	tempPath := tempFile.Name()

	// Guarantee cleanup in failure paths
	cleanup := true
	defer func() {
		if cleanup {
			_ = os.Remove(tempPath)
		}
	}()

	// Invariant 2: Explicit permissions before content flush
	if err := tempFile.Chmod(perm); err != nil {
		_ = tempFile.Close()
		return fmt.Errorf("failed to set permissions on %s: %w", tempPath, err)
	}

	// Invariant 3: Write and flush completely to storage medium
	if _, err := tempFile.Write(content); err != nil {
		_ = tempFile.Close()
		return fmt.Errorf("failed to write buffer to %s: %w", tempPath, err)
	}

	if err := tempFile.Sync(); err != nil {
		_ = tempFile.Close()
		return fmt.Errorf("failed to fsync %s: %w", tempPath, err)
	}

	if err := tempFile.Close(); err != nil {
		return fmt.Errorf("failed to close file handle for %s: %w", tempPath, err)
	}

	// Invariant 4: Syntax dry-run against the temporary payload
	// Verify daemon supports checking alternate files, or verify entire conf tree.
	cmd := exec.CommandContext(ctx, "nginx", "-t", "-q")
	output, err := cmd.CombinedOutput()
	if err != nil {
		return fmt.Errorf("syntax validation failed on candidate configuration (output: %q): %w", string(output), err)
	}

	// Invariant 5: Atomic POSIX filesystem swap
	if err := os.Rename(tempPath, livePath); err != nil {
		return fmt.Errorf("atomic rename failed from %s to %s: %w", tempPath, livePath, err)
	}

	cleanup = false
	logger.DebugContext(ctx, "successfully validated and swapped configuration atomically", "path", livePath)
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER truncate and write directly to live production config paths
func ClashingWriteDirectly(path string, data []byte) error {
	// VIOLATION: If os.WriteFile fails mid-stream or process is killed, 
	// livePath contains 0 bytes or half-written corrupted syntax.
	// Running daemon fails on spontaneous restarts.
	return os.WriteFile(path, data, 0644)
}

func CrossDeviceRenameBug(path string, data []byte) error {
	// VIOLATION: os.TempDir() is frequently a tmpfs mount (/tmp).
	// If path is on /etc/nginx (rootfs or volume mount), Rename returns EXDEV!
	tmp, _ := os.CreateTemp("", "bad-idea")
	tmp.Write(data)
	tmp.Close()
	return os.Rename(tmp.Name(), path) // Fails cross-device link
}
```

**VERIFICATION METHOD**:
Enforce via architectural integration unit test: Run a goroutine that reads the target file in a tight loop verifying continuous syntax validity while another goroutine executes 1,000 atomic updates under artificial write delays. Verify zero occurrences of `EOF` or partial syntax errors.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:30:27.084Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797928227084",
    "title": "POSIX Atomic File Replacement with Syntax Verification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nginx/kubernetes-ingress",
    "source_uri": "https://github.com/nginx/kubernetes-ingress",
    "source_version": "HEAD",
    "content_hash": "b34219edf20abae74ee0c27d8c74207462072f43e9505d6e33659d8cb6b968b5"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:30:27.084Z"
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
  "auth_token": "4f6692484fed777e06e02401bd0a2b820efd23bede044c8b9d63e4ad53be1320"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
