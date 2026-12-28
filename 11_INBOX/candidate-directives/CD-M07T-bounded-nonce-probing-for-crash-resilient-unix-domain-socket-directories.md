# Candidate Directive: [CD-M07T] Bounded Nonce Probing for Crash-Resilient Unix Domain Socket Directories

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs/sheprd",
  "source_url": "https://github.com/sheprd-labs/sheprd",
  "source_version": "d9e6f1d9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T11:16:17.177Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sheprd-labs-sheprd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd) (Revision: `d9e6f1d9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T11:16:17.177Z`  
> **Learning ID**: `learn-github-sheprd-labs-sheprd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When generating filesystem paths for IPC control sockets, named pipes, or transient lock directories keyed to Process IDs (PID), code **MUST NOT** assume that a matching PID implies an active, healthy master process, and **MUST NOT** reuse an existing directory unverified. Instead, the runtime **MUST** implement an atomic directory creation call (`DirBuilder::new().mode(0o700).create(...)` / `O_CREAT | O_EXCL`) within a bounded retry loop incrementing a monotonic counter (`MAX_TAKEN = 256`), skipping orphaned paths left by abnormal terminations.

**WHY**:
Modern operating systems, container runtimes, and CI runners aggressively recycle PIDs. If a previous process is killed (`SIGKILL`, kernel OOM, or power fault), it leaves its control socket directory intact on `/tmp`. When a newly spawned process inherits that exact PID, an unchecked path creation fails with `EEXIST`. If the software attempts to reuse the existing directory, it risks socket hijacking or protocol desynchronization. If it immediately fails, all downstream commands fall back to unmultiplexed connections, triggering connection pool exhaustion and rate limits.

**WHEN TO APPLY**:
Any daemon, CLI tool, or desktop application managing Unix Domain Socket control paths, SSH multiplexing (`ControlMaster`), local IPC fifos, or IPC lock files.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    fs::DirBuilder,
    io,
    os::unix::fs::DirBuilderExt,
    path::{Path, PathBuf},
    sync::atomic::{AtomicU64, Ordering},
};

const MAX_TAKEN: usize = 256;

pub struct ControlDir(PathBuf);

impl ControlDir {
    pub fn create_in(temp: &Path, prefix: &str) -> io::Result<Self> {
        static NEXT: AtomicU64 = AtomicU64::new(1);
        let mut tries = 0;
        loop {
            let name = format!(
                "{prefix}-{}-{}",
                std::process::id(),
                NEXT.fetch_add(1, Ordering::Relaxed)
            );
            let path = temp.join(name);
            
            // Atomic creation with owner-only (0700) permissions:
            // Fails with AlreadyExists if another process or a previous crashed
            // instance with the same PID left this directory behind.
            match DirBuilder::new().mode(0o700).create(&path) {
                Ok(()) => return Ok(Self(path)),
                Err(err) if err.kind() == io::ErrorKind::AlreadyExists && tries < MAX_TAKEN => {
                    tries += 1;
                }
                Err(err) => return Err(err),
            }
        }
    }

    pub fn path(&self) -> &Path {
        &self.0
    }
}

impl Drop for ControlDir {
    fn drop(&mut self) {
        let _ = std::fs::remove_dir_all(&self.0);
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER blindly create or reuse a PID-based socket directory.
pub fn create_unsafe(prefix: &str) -> PathBuf {
    let path = std::env::temp_dir().join(format!("{prefix}-{}", std::process::id()));
    if path.exists() {
        // HAZARD: Reusing stale directory left by dead process or foreign user
        return path; 
    }
    std::fs::create_dir(&path).unwrap(); // PANIC or crashes on PID reuse!
    path
}
```

**VERIFICATION METHOD**:
Automated integration test using a virtual temporary directory that pre-populates dummy directories matching the current process ID and consecutive counter numbers (`stem-number`), verifying that the factory skips existing directories without deleting them, finds the first unused slot within `MAX_TAKEN`, and cleans up only its own directory on `drop`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:17.175Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456577175",
    "title": "Bounded Nonce Probing for Crash-Resilient Unix Domain Socket Directories",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs/sheprd",
    "source_uri": "https://github.com/sheprd-labs/sheprd",
    "source_version": "HEAD",
    "content_hash": "9f21fca21b41793faf3940a7d817f78e2037a36b23b9038018b4c7d4b22780c8"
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:17.175Z"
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
  "auth_token": "b59ba1b12e8d573f0ae9ae6f028e856819986c5114723ede695679adb64fa561"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
