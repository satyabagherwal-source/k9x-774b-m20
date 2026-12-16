# Candidate Directive: [CD-DZLL] Dual-Lock Location Arbitration & State Invalidation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T06:38:03.725Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T06:38:03.725Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:38:03.896Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797403083896",
    "title": "Dual-Lock Location Arbitration & State Invalidation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai-zvec-grep-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6537ca013133348bd38ea409d1c276856e60d79899548893717ce828ecc58416"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:38:03.896Z"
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
  "auth_token": "f83a6adcfeae3318c37f811793607354fd6d5be98a9da1dde9203a02362b315b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
