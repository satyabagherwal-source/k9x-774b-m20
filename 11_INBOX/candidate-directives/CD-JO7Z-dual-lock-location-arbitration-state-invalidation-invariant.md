# Candidate Directive: [CD-JO7Z] Dual-Lock Location Arbitration & State Invalidation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "b750627e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T20:54:37.151Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `b750627e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T20:54:37.151Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an application permits externalizing stateful workspace directories via global configuration registrations, the system MUST verify the effective storage directory and acquire both the Location Lock and the Configuration Lock before modifying or cleaning up registration records. The system MUST explicitly release large in-memory buffers prior to allocating subsequent parser structures and MUST invalidate in-flight runtime status snapshots before executing relocation or drop operations.

**WHY**:
Failing to acquire both the individual resource lock and the global configuration lock creates Time-of-Check to Time-of-Use (TOCTOU) race conditions. An uncoordinated daemon poll can read a partially rewritten registration file or access an unregistered path, throwing false `RESOURCE_BUSY` errors. Furthermore, deleting metadata before dropping active runtime references leaves dangling file descriptors and orphaned lock files (e.g., `credentials.key`), permanently wedging subsequent retries.

**WHEN TO APPLY**:
Apply to any daemon, CLI, or microservice architecture that supports dynamic path mapping, relocatable workspace databases, or multi-process shared data roots across operating systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use tokio::sync::Mutex;

pub struct WorkspaceRuntimeManager {
    runtimes: Mutex<std::collections::HashMap<PathBuf, RuntimeActivity>>,
    config_lock: Mutex<()>,
}

impl WorkspaceRuntimeManager {
    pub async fn drop_index(&self, options: &InfoOptions) -> Result<DropResult, EngineError> {
        // 1. Resolve canonical workspace root without assuming in-tree storage exists
        let canonical_root = resolve_drop_root(options.root.as_deref())?;

        // 2. Acquire configuration lock to arbitrate global registry mutation
        let _config_guard = self.config_lock.lock().await;

        // 3. Acquire activity lock for specific workspace root to halt concurrent queries
        let _activity = self.activity_for_root(&canonical_root)?;

        // 4. Invalidate status snapshots and cancel in-flight scheduler jobs
        self.invalidate_status(&canonical_root);
        self.inner.scheduler.cancel_root(&canonical_root);

        // 5. Query effective storage directory under lock
        let storage_dir = resolve_workspace_storage(&canonical_root)?;

        // 6. Execute atomic filesystem purge and update registration file
        let drop_result = purge_storage_and_unregister(&canonical_root, &storage_dir).await?;

        // 7. Cleanup orphan lockfiles if initial build failed
        cleanup_orphaned_keys(&storage_dir).await?;

        Ok(drop_result)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Hardcoding metadata paths or dropping mapping before locking runtime
pub async fn bad_drop_index(root: &Path) -> Result<bool, EngineError> {
    // BUG 1: Assumes storage is always at root/.zvec-grep/manifest.json
    let manifest = root.join(".zvec-grep").join("manifest.json");
    if manifest.exists() {
        std::fs::remove_dir_all(root.join(".zvec-grep"))?; // BUG 2: Deletes files while daemon holds open FDs
    }
    // BUG 3: Unregisters from global config without config lock; races with parallel queries
    unregister_mapping(root)?;
    Ok(true)
}
```

**VERIFICATION METHOD**:
Verify using concurrent integration harnesses: spawn a background polling loop executing `zg --status` while simultaneously triggering `zg --index --drop` and `zg --index --rebuild --index-dir /tmp/alt`. Assert that zero invocations return `RESOURCE_BUSY`, zero `credentials.key` or `.lock` artifacts remain in the old storage directory, and exit codes remain strictly deterministic.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T20:54:37.148Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797368077148",
    "title": "Dual-Lock Location Arbitration & State Invalidation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "e4776f1ae2273f737f4fa0868f485a54567c24dafc4a265eafc2ddac5890b118"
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
        "Harvested/verified timestamp recorded: 2026-12-15T20:54:37.148Z"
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
  "auth_token": "2141f841b2687c1ccea3bbce8eb65fd38c767fae681f003ccde390039413c5a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
