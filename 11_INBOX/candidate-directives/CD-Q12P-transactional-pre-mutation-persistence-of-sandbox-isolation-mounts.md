# Candidate Directive: [CD-Q12P] Transactional Pre-Mutation Persistence of Sandbox Isolation Mounts

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:08:25.740Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:08:25.740Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before publishing, activating, or passing any filesystem isolation directory or mount point to an untrusted worker, the host system MUST flush all pending directory and target identities to durable storage via atomic rename and directory synchronization (`fsync`). If zero changes occurred, disk I/O MUST be skipped.

**WHY**:
If a process crashes or is killed by an OS signal (e.g., `SIGKILL`, OOM killer) between the time a physical directory structure is mounted/linked into a sandbox and the time its journal metadata is committed, an abort-and-cleanup recovery routine will read an outdated mount registry. Consequently, target bind-mounts or exposed host directories will remain orphaned, leaking privileged directories into subsequently spawned sandboxes or leaving orphaned locks across reboots. Conversely, flushing every individual mount element synchronously during assembly induces $O(N)$ disk sync thrashing.

**WHEN TO APPLY**:
- Local-first execution sandboxes (Landlock, bubblewrap, Docker runtimes, mount namespaces).
- Filesystem workspace projections where host paths are exposed to agent workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, File, OpenOptions};
use std::path::{Path, PathBuf};

pub struct MountRegistry {
    directory: PathBuf,
    targets: Vec<Target>,
    persisted_targets: usize,
    root: PathBuf,
}

impl MountRegistry {
    /// Atomic batch-persisting of mount records
    pub fn persist(&mut self) -> Result<(), std::io::Error> {
        // Fast path: avoid disk write & fsync thrashing if no new targets were registered
        if self.persisted_targets == self.targets.len() {
            return Ok(());
        }

        let pending = self.directory.join("pending.json");
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .truncate(true)
            .open(&pending)?;

        serde_json::to_writer(&mut file, &self.targets)?;
        file.sync_all()?;

        // Atomic swap to target record file
        let record = self.directory.join("RECORD");
        fs::rename(&pending, &record)?;

        // Force directory entry updates to disk on POSIX systems
        File::open(&self.directory)?.sync_all()?;
        File::open(&self.root)?.sync_all()?;

        self.persisted_targets = self.targets.len();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:08:25.969Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189705969",
    "title": "Transactional Pre-Mutation Persistence of Sandbox Isolation Mounts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9e7d5a0f84b4dde77a33d8e3337edcdcd938a308f5fe85ee316c75b141329259"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:08:25.969Z"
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
  "auth_token": "dc7ebb07f24f845d0962afb2ca46de588867fc6e0f2f26995549a66e3571b6c3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
