# Candidate Directive: [CD-M4U7] Bounded Nonce Probing for Crash-Resilient Unix Domain Socket Directories

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs-sheprd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T11:16:22.955Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sheprd-labs-sheprd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs-sheprd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T11:16:22.955Z`  
> **Learning ID**: `LEARN-EVO-sheprd-labs-sheprd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:23.163Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456583163",
    "title": "Bounded Nonce Probing for Crash-Resilient Unix Domain Socket Directories",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs-sheprd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6e58946ff52da12c8e642a1820364ca0acf72634971843e4c011b57ce68d6c03"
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:23.164Z"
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
  "auth_token": "62579d36fdf006983226500ef587b16315d258c4de554f7e4a99cda92af8c608"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
