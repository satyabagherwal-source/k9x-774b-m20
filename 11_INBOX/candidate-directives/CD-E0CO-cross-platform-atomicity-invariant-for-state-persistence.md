# Candidate Directive: [CD-E0CO] Cross-Platform Atomicity Invariant for State Persistence

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "54543f75",
  "license": "MIT",
  "timestamp": "2026-12-19T09:17:03.432Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `54543f75`).  
> **License**: MIT | **Timestamp**: `2026-12-19T09:17:03.432Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting critical application state or configuration to disk across operating systems, state updates **MUST** use the temporary-file-write-sync-close-rename pattern inside the exact same filesystem directory as the target file. On Windows platforms, the enclosing process **MUST** hold an active mutual exclusion lock across both the state-file read and replace-rename operations to prevent file sharing violations (`ERROR_SHARING_VIOLATION`).

**WHY**:
Windows does not permit an atomic `os.Rename` or file overwrite if any other handle in the current process (or a concurrent goroutine) holds an open reader on the destination file. Furthermore, moving across different filesystem boundaries or temp directories breaks atomic directory renames on POSIX. Failing to synchronize readers and writers leads to corrupted JSON state files or unhandled OS permission errors during parallel version updates.

**WHEN TO APPLY**:
Configuration persistence, template metadata tracking, and CLI cache synchronization on multi-threaded, cross-platform environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package state

import (
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"sync"
)

type ConfigManager struct {
	lock sync.Mutex
	path string
}

func (cm *ConfigManager) AtomicUpdate(updateFn func(data []byte) ([]byte, error)) error {
	cm.lock.Lock()
	defer cm.lock.Unlock()

	// 1. Read under lock so Windows cannot fail concurrent rename
	data, err := os.ReadFile(cm.path)
	if err != nil && !os.IsNotExist(err) {
		return fmt.Errorf("read failed: %w", err)
	}

	newData, err := updateFn(data)
	if err != nil {
		return err
	}

	dir := filepath.Dir(cm.path)
	if err := os.MkdirAll(dir, 0o700); err != nil {
		return fmt.Errorf("mkdir failed: %w", err)
	}

	// 2. Write temp file in the SAME directory to ensure same filesystem mount
	temp, err := os.CreateTemp(dir, "."+filepath.Base(cm.path)+"-*")
	if err != nil {
		return fmt.Errorf("create temp failed: %w", err)
	}
	tempPath := temp.Name()

	cleanup := true
	defer func() {
		if cleanup {
			_ = temp.Close()
			_ = os.Remove(tempPath)
		}
	}()

	if err := temp.Chmod(0o600); err != nil {
		return err
	}
	if _, err := temp.Write(newData); err != nil {
		return err
	}
	if err := temp.Sync(); err != nil {
		return err
	}
	// 3. Must CLOSE handle before renaming on Windows
	if err := temp.Close(); err != nil {
		return err
	}

	// 4. Atomic replacement
	if err := os.Rename(tempPath, cm.path); err != nil {
		return fmt.Errorf("atomic rename failed: %w", err)
	}

	cleanup = false
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Creating temp file in default os.TempDir and direct rename
func BadSaveState(targetPath string, data []byte) error {
	// FAILS across volume boundaries (e.g. /tmp on tmpfs vs /home on ext4)
	tmp, _ := os.CreateTemp("", "state-*") 
	tmp.Write(data)
	// FAILS ON WINDOWS: Target may be held open by concurrent ReadFile
	return os.Rename(tmp.Name(), targetPath) 
}
```

**VERIFICATION METHOD**:
Run high-concurrency race tests on a Windows CI runner (`windows-latest`) spawning 50 goroutines simultaneously reading and writing to the state file:
```bash
go test -v -race -run TestConcurrentStatePersistence ./pkg/catalog/config/...
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:17:03.432Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671823432",
    "title": "Cross-Platform Atomicity Invariant for State Persistence",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "654407cafa8f02f1ba0368fade16de97327e91a087aa4c6a7b89cbbcdd78fb4c"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:17:03.432Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ebe24add28087d8ea29b88c943ffbaa11490a779f82051715ae836acbd42df6a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
