# Candidate Directive: [CD-HPMB] Bidirectional Echo-Suppression Fence for File-Watcher IPC Loops

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang-skills-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T10:44:56.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingkongliang-skills-manager-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang-skills-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T10:44:56.970Z`  
> **Learning ID**: `LEARN-EVO-xingkongliang-skills-manager-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an application monitors directories using asynchronous file watchers while concurrently mutating those same directories via internal operational workflows (sync, copy, prune, migration), the system MUST NOT allow internal disk writes to emit generic refresh notifications back into the UI IPC pipeline. 

The watcher subsystem MUST implement a monotonic, path-scoped echo-suppression fence that:
1. Records write leases containing specific absolute root prefixes and a monotonically increasing deadline (`now + DELAY`).
2. Evaluates incoming watcher events against the fence.
3. Drops pure internal write echoes (`SelfWrite`).
4. Defers (buffers) events that touch foreign paths outside the suppressed root, emitting them once the mute window elapses.
5. Drops all file events where any component belongs to internal metadata engines (such as `.git/`).

**WHY**:
Failing to fence internal writes creates infinite cyclic storms:
`User Action` $\to$ `Backend Sync Write` $\to$ `OS FS Event` $\to$ `File Watcher Fire` $\to$ `IPC emit("refresh")` $\to$ `Frontend Query` $\to$ `Auto-repair / Git fetch` $\to$ `Disk Write` $\to$ `Infinite Loop`.

Furthermore, naive boolean mutes (`is_writing = true/false`) drop genuine user edits that happen concurrently on unmanaged files during a sync operation.

**WHEN TO APPLY**:
- Real-time synchronized desktop applications (Tauri, Electron, Flutter).
- Agent runtimes continuously indexing local workspace directories.
- Bidirectional Git or cloud sync clients.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Production Pattern: Rust Monotonic Path-Scoped Mute Fence
use std::path::{Path, PathBuf};
use std::sync::{Mutex, OnceLock};
use std::time::Instant;

static EPOCH: OnceLock<Instant> = OnceLock::new();
static MUTE_STATE: OnceLock<Mutex<MuteState>> = OnceLock::new();

#[derive(Default)]
struct MuteState {
    deadline_ms: u64,
    roots: Vec<PathBuf>,
}

fn now_ms() -> u64 {
    EPOCH.get_or_init(Instant::now).elapsed().as_millis() as u64
}

fn mute_guard() -> &'static Mutex<MuteState> {
    MUTE_STATE.get_or_init(|| Mutex::new(MuteState::default()))
}

pub fn mute_self_writes(target: &Path, duration_ms: u64) {
    let now = now_ms();
    let mut state = mute_guard().lock().unwrap();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T10:44:57.202Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798454697202",
    "title": "Bidirectional Echo-Suppression Fence for File-Watcher IPC Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingkongliang-skills-manager-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4902ffbe064411a4f738d7efeb5835146e74fc1e210a14abb9a79c23f8b73bbb"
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
        "Harvested/verified timestamp recorded: 2026-12-28T10:44:57.202Z"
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
  "auth_token": "d4f4d435505dc28175e8b1325be792a273419e42ddf60f4edcecd17d2b4b2b14"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
