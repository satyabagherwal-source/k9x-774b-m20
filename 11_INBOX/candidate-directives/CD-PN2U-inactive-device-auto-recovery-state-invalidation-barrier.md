# Candidate Directive: [CD-PN2U] Inactive Device Auto-Recovery State Invalidation Barrier

<!-- PROVENANCE_START
{
  "source_repository": "aome510/spotify-player",
  "source_url": "https://github.com/aome510/spotify-player",
  "source_version": "9bf5323b",
  "license": "MIT",
  "timestamp": "2026-12-26T07:03:49.782Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aome510-spotify-player",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510/spotify-player](https://github.com/aome510/spotify-player) (Revision: `9bf5323b`).  
> **License**: MIT | **Timestamp**: `2026-12-26T07:03:49.782Z`  
> **Learning ID**: `learn-github-aome510-spotify-player`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    async fn transfer_playback(&self, _id: &str, _play: bool) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    async fn next_track(&self, _id: &str) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    async fn previous_track(&self, _id: &str) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    fn trigger_sync(&self) {}
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Transferring with active playback enabled on skip commands
pub async fn recover_and_skip_broken(&mut self, device_id: &str) -> Result<(), Box<dyn std::error::Error>> {
    // BUG: Track resumes playing before the next_track command arrives, causing audio stutter
    self.transfer_playback(device_id, true).await?;
    self.next_track(device_id).await?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Mock the Spotify Connect Web API. Issue a `Next` command when device playback is reported inactive (`404`). Trace calls to verify:
1. `PUT /v1/me/player` payload has `{"play": false}`.
2. `POST /v1/me/player/next` is called subsequent to the transfer.
3. No audio output occurs on the prior track.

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
    "title": "Inactive Device Auto-Recovery State Invalidation Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510/spotify-player",
    "source_uri": "https://github.com/aome510/spotify-player",
    "source_version": "HEAD",
    "content_hash": "62cecd3d788cf2795a8fdbca3f92fea5e7362fc42b5be57720373ebf9a075a34"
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
  "auth_token": "868a3f6aa991b82361295f074c1ce2bb99bf1d6dfa222d6675c532cbfdcee9dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
