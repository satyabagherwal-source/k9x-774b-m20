# Candidate Directive: [CD-PN2T] Post-Mutation Local Cache Invalidation on Compound Sequence Failures

<!-- PROVENANCE_START
{
  "source_repository": "aome510/spotify-player",
  "source_url": "https://github.com/aome510/spotify-player",
  "source_version": "9bf5323b",
  "license": "MIT",
  "timestamp": "2026-12-26T07:03:49.781Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aome510-spotify-player",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510/spotify-player](https://github.com/aome510/spotify-player) (Revision: `9bf5323b`).  
> **License**: MIT | **Timestamp**: `2026-12-26T07:03:49.781Z`  
> **Learning ID**: `learn-github-aome510-spotify-player`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```rust
// ANTI-PATTERN: Retaining cache or mutating only after complete sequence
pub async fn replace_item_broken(
    &mut self,
    playlist_uri: &str,
    old_id: &str,
    new_id: &str,
) -> Result<()> {
    self.remote_remove(playlist_uri, old_id).await?;
    self.remote_add(playlist_uri, new_id).await?; // If this fails, remote had item removed,

    // BUG: If remote_add returns Err, cache is NOT cleared!
    // UI continues to think the old track exists, causing out-of-sync panics on next playback.
    self.caches.remove(playlist_uri);
    Ok(())
}
```

**VERIFICATION METHOD**:
Construct an integration test with an injected fault injector: configure `remote_remove` to return `200 OK` and `remote_add` to return `500 Internal Server Error`. Assert that after calling `replace_item`, `caches.get(playlist_uri)` is strictly `None`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T07:03:49.781Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798268629781",
    "title": "Post-Mutation Local Cache Invalidation on Compound Sequence Failures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510/spotify-player",
    "source_uri": "https://github.com/aome510/spotify-player",
    "source_version": "HEAD",
    "content_hash": "fa9db5151b702cce6b5cb517104df013435388ae60808a05d4450e5cc60cc119"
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
        "Harvested/verified timestamp recorded: 2026-12-26T07:03:49.781Z"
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
  "auth_token": "874134a5d7583d7fcb78fae7ea4a96761b671fa71ba583dd422a4059d406f3bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
