# Candidate Directive: [CD-OZ4Y] Lockfile Collision Recovery with Ephemeral Header Grace Periods

<!-- PROVENANCE_START
{
  "source_repository": "EL4CTEO/fast-anything",
  "source_url": "https://github.com/EL4CTEO/fast-anything",
  "source_version": "36630542",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:35:36.418Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-el4cteo-fast-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) (Revision: `36630542`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:35:36.418Z`  
> **Learning ID**: `learn-github-el4cteo-fast-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating multi-process file locking via `O_CREAT | O_EXCL` (`wx` flags), locking code MUST NOT treat an empty lockfile or PID `0` read as a terminal, unrecoverable lock contention. Instead, implementations MUST inspect the lockfile modification timestamp (`mtimeMs`) against an explicit crash grace window (e.g., 30,000ms), purge stale zero-byte headers left behind by prematurely terminated processes, and retry acquisition.

**WHY**:
Systems writing metadata (such as PID or process start tokens) into newly created lockfiles exhibit a non-atomic Time-Of-Creation-To-Writing window. If the locking process receives `SIGKILL`, encounters a runtime panic, or suffers machine power failure between creating the file via `wx` and populating its PID, the lockfile remains permanently 0-bytes on disk. Naive readers parsing `Number(readFileSync(lock, 'utf8'))` evaluate `0` or `NaN`, permanently wedging subsequent runs into starvation or unhandled aborts.

**WHEN TO APPLY**:
In all file-system-based multi-process mutual exclusion locks, task schedulers, and workspace session managers across local CLI/agent tooling.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { openSync, closeSync, readFileSync, writeFileSync, unlinkSync, statSync } from 'node:fs';

export class ProcessLock {
  constructor(
    private readonly lockPath: string,
    private readonly staleGraceMs: number = 30_000
  ) {}

  public acquire(maxRetries: number = 2): void {
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        // Atomic creation: fails with EEXIST if file already present
        const fd = openSync(this.lockPath, 'wx');
        try {
          writeFileSync(fd, `${process.pid}\n`, 'utf8');
        } finally {
          closeSync(fd);
        }
        return; // Lock successfully acquired
      } catch (err: unknown) {
        const error = err as NodeJS.ErrnoException;
        if (error.code !== 'EEXIST') {
          throw error;
        }

        // Lock file exists: analyze owner liveness
        let lockPid = 0;
        try {
          const content = readFileSync(this.lockPath, 'utf8').trim();
          lockPid = Number(content);
        } catch {
          // File may have been removed concurrently; retry loop
          continue;
        }

        if (!lockPid) {
          // Empty or corrupted lock file left by crash between creation and write
          let fileMtime = 0;
          try {
            fileMtime = statSync(this.lockPath).mtimeMs;
          } catch {
            continue; // Vanished concurrently
          }

          const elapsedMs = Date.now() - fileMtime;
          if (elapsedMs < this.staleGraceMs) {
            throw new Error(`Another process is initializing (lock age: ${elapsedMs}ms).`);
          }

          // Lock is confirmed stale/abandoned: clean up and retry
          try {
            unlinkSync(this.lockPath);
          } catch {
            // Ignored if raced
          }
          continue;
        }

        // Check if owner process is active
        try {
          // Signal 0 tests existence without terminating process
          process.kill(lockPid, 0);
          throw new Error(`Session locked by active PID ${lockPid}.`);
        } catch (killErr: unknown) {
          const sysErr = killErr as NodeJS.ErrnoException;
          if (sysErr.code === 'ESRCH') {
            // Process does not exist: orphan lock cleanup
            try {
              unlinkSync(this.lockPath);
            } catch {
              // Concurrently unlinked
            }
            continue;
          }
          throw killErr;
        }
      }
    }
    throw new Error(`Failed to acquire lock ${this.lockPath} after retries.`);
  }

  public release(): void {
    try {
      unlinkSync(this.lockPath);
    } catch {
      // Best-effort cleanup
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// DEFECTIVE PATTERN: Crashes permanently if prior run died before writeFileSync
function lockSession(lockFile: string) {
  try {
    const fd = fs.openSync(lockFile, 'wx');
    fs.writeFileSync(fd, `${process.pid}`);
    fs.closeSync(fd);
  } catch (e) {
    const pid = Number(fs.readFileSync(lockFile, 'utf8'));
    if (!pid) {
      // BUG: Permanently blocks all subsequent runs if the file is 0 bytes
      throw new Error('Another comparison is starting');
    }
    process.kill(pid, 0);
  }
}
```

**VERIFICATION METHOD**:
Unit test that executes `fs.writeFileSync(lockFile, '')`, sets lockfile `mtime` to `Date.now() - 35_000`, verifies `acquire()` deletes the dead lock and obtains ownership, and verifies that if `mtime` is within `10_000ms`, `acquire()` rejects execution.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:35:36.417Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191336417",
    "title": "Lockfile Collision Recovery with Ephemeral Header Grace Periods",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "EL4CTEO/fast-anything",
    "source_uri": "https://github.com/EL4CTEO/fast-anything",
    "source_version": "HEAD",
    "content_hash": "f0f30eae8de9b0fe7a1d2ba0ad3a895bdc290746362b594de9c2db0a9d18088e"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:35:36.417Z"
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
  "auth_token": "c5d72406e9068403590bddd908d86d14bf6101e9438f912d6db872d43492eab6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
