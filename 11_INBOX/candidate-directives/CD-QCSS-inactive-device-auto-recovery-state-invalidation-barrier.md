# Candidate Directive: [CD-QCSS] Inactive Device Auto-Recovery State Invalidation Barrier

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
When an operation targeted at a local/integrated media playback device fails due to device inactivity (`404 Not Found`), the client **MUST** invalidate its local buffered playback representation before attempting device transfer or re-activation. If an automated recovery transfer is performed for a track skip (Next/Previous), playback **MUST** be transferred in a paused state (`play: false`) prior to issuing the skip command.

**WHY**:
When a device is idle, Spotify deactivates the session endpoint. If an application attempts to skip to the next track on an inactive integrated device, simply issuing `transfer_playback(..., play: true)` will immediately start streaming the *current* track from the beginning, creating an audible audio artifact before the subsequent `next_track` call arrives. Furthermore, if the buffered state is not wiped, subsequent asynchronous status pollers will continue to assert that the old device is actively playing the previous track.

**WHEN TO APPLY**:
In any client integrating Spotify Connect, Librespot, or IoT media sinks where the control plane (Web REST API) and audio plane (Spirc/P2P socket) maintain loosely coupled lifecycle states.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, PartialEq, Eq)]
pub enum InactiveDeviceAction {
    Play,
    Next,
    Previous,
}

pub struct PlayerController {
    buffered_device: Option<String>,
}

impl PlayerController {
    pub async fn recover_and_skip(
        &mut self,
        device_id: &str,
        action: InactiveDeviceAction,
    ) -> Result<(), Box<dyn std::error::Error>> {
        // Step 1: Clear stale buffered state so UI/event-loops don't query dead targets
        self.buffered_device = None;

        // Step 2: Transfer playback. INVARIANT: skips must transfer PAUSED to prevent
        // the unskipped track from playing for a few hundred milliseconds.
        let start_playing = action == InactiveDeviceAction::Play;
        self.transfer_playback(device_id, start_playing).await?;

        // Step 3: Issue navigation command
        let res = match action {
            InactiveDeviceAction::Play => Ok(()),
            InactiveDeviceAction::Next => self.next_track(device_id).await,
            InactiveDeviceAction::Previous => self.previous_track(device_id).await,
        };

        // Always trigger state sync even if skip fails (device was still transferred)
        self.trigger_sync();
        res?;
        Ok(())
    }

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
    "title": "Inactive Device Auto-Recovery State Invalidation Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510-spotify-player-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "918d7708513d7a831910638c0e7f2803a23a3eb8262c7209d0b5ae9a1e93939b"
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
  "auth_token": "7d6c8c06b7bc533b121576db9e9a64011178fef1237c3e28cccb7af4ac0d011e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
