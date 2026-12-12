# Candidate Directive: [CD-D5M2] preserve directory read errors and parallelize listings

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "435740bf",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-12T11:10:40.298Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `435740bf`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-12T11:10:40.298Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ragfs/src/plugins/localfs/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `435740bf`: localfs): preserve directory read errors and parallelize listings. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ragfs/src/plugins/localfs/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
use futures::{StreamExt, TryStreamExt};
use std::sync::{Arc, LazyLock, Mutex};
use tokio::sync::Semaphore;
const SERIAL_METADATA_THRESHOLD: usize = 4;
const METADATA_IO_BUDGET: usize = 64;
static METADATA_IO: LazyLock<Arc<Semaphore>> =
    LazyLock::new(|| Arc::new(Semaphore::new(METADATA_IO_BUDGET)));

/// Hold completed small listings or entries awaiting parallel metadata reads.
enum DirectoryListing {
    Ready(Vec<FileInfo>),
    Pending(Vec<io::Result<fs::DirEntry>>),
}

    /// Return target file information for `entry`, or None if its target disappeared.
    fn read_entry_info(entry: fs::DirEntry) -> Result<Option<FileInfo>> {
        Ok(Self::read_entry_metadata(&entry)?.map(|metadata| FileInfo::new(
            entry.file_name().to_string_lossy().to_string(),
            metadata.len(),
            if metadata.is_dir() { 0o755 } else { 0o644 },
            metadata.modified().unwrap_or(std::time::SystemTime::UNIX_EPOCH),
            metadata.is_dir(),
        )))
    }

        if matches!(error.kind(), ErrorKind::NotFound | ErrorKind::NotADirectory) {
        if error.kind() == ErrorKind::IsADirectory {
    /// Run blocking local filesystem work on Tokio's shared blocking
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
use std::sync::{Arc, Mutex};
        if error.kind() == std::io::ErrorKind::NotFound {
        if error.kind() == std::io::ErrorKind::IsADirectory {
    /// Run blocking local filesystem work on a dedicated thread.
        let data = fs::read(&local_path).map_err(|e| Self::map_error(path, e))?;
        let entries = Self::run_blocking_fs(move || {
            // Check if directory exists
            if !local_path.exists() {
                ret
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `435740bf` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:10:40.296Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797073840296",
    "title": "preserve directory read errors and parallelize listings",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine/OpenViking",
    "source_uri": "https://github.com/volcengine/OpenViking",
    "source_version": "HEAD",
    "content_hash": "0b91bb64985597af0728208f3ce57bb2c41a3ea884465163b395ddeddd455eee"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:10:40.296Z"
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
  "auth_token": "941247bc35de5918554695e62a809392486d8a0461968593e164011aa7fc281b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
