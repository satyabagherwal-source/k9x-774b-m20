# Candidate Directive: [CD-QCSR] Post-Mutation Local Cache Invalidation on Compound Sequence Failures

<!-- PROVENANCE_START
{
  "source_repository": "aome510-spotify-player-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T07:04:22.953Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aome510-spotify-player-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510-spotify-player-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T07:04:22.953Z`  
> **Learning ID**: `LEARN-EVO-aome510-spotify-player-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an operation consists of a compound sequence (e.g., delete-then-add, or reorder), the local state cache **MUST NOT** be updated optimistically before all upstream remote calls succeed. If any intermediate remote mutation succeeds before a subsequent mutation fails, the client **MUST** explicitly purge/evict the entire cached entity rather than leaving it in a desynchronized state.

**WHY**:
If a user replaces an item in a playlist, the application issues `playlist_remove_items` followed by `playlist_add_items`. If `playlist_remove_items` succeeds on Spotify's servers, but `playlist_add_items` encounters a network timeout, socket termination, or payload rejection, the remote playlist no longer contains the track. If the local cache is retained or optimistically updated, the UI shows stale data. Purging the cache forces an authoritative refetch upon the next access.

**WHEN TO APPLY**:
In any stateful caching system layered on top of distributed microservices or non-transactional REST APIs where rollbacks cannot be atomically coordinated across multiple HTTP endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use anyhow::{Context, Result};
use std::collections::HashMap;

pub struct PlaylistManager {
    caches: HashMap<String, Vec<String>>, // URI -> Tracks
}

impl PlaylistManager {
    pub async fn replace_item(
        &mut self,
        playlist_uri: &str,
        old_id: &str,
        new_id: &str,
    ) -> Result<()> {
        // Step 1: Remote removal
        self.remote_remove(playlist_uri, old_id)
            .await
            .context("failed to remove existing item")?;

        // Step 2: Remote add
        let add_result = self.remote_add(playlist_uri, new_id).await;

        // INVARIANT: Invalidate local cache regardless of step 2 outcome,
        // because step 1 permanently mutated remote state.
        self.caches.remove(playlist_uri);

        // Fail downstream after cache cleanup
        add_result.context("failed to append new item after removing old occurrence")?;

        Ok(())
    }

    async fn remote_remove(&self, _uri: &str, _id: &str) -> Result<()> { Ok(()) }
    async fn remote_add(&self, _uri: &str, _id: &str) -> Result<()> { Ok(()) }
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T07:04:23.115Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798268663115",
    "title": "Post-Mutation Local Cache Invalidation on Compound Sequence Failures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510-spotify-player-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "811cf1e269fd4c8da85cceb862682321ed218472b9a07f2c948b352eb55e93b6"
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
        "Harvested/verified timestamp recorded: 2026-12-26T07:04:23.115Z"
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
  "auth_token": "ae961ee879fd784f027218863536541fd1cc60bf6bebcaafb2e6fc8ab514de52"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
