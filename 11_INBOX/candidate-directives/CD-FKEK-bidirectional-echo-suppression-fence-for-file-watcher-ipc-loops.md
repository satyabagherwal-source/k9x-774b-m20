# Candidate Directive: [CD-FKEK] Bidirectional Echo-Suppression Fence for File-Watcher IPC Loops

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang/skills-manager",
  "source_url": "https://github.com/xingkongliang/skills-manager",
  "source_version": "28c9f62e",
  "license": "MIT",
  "timestamp": "2026-12-28T10:43:17.132Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingkongliang-skills-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) (Revision: `28c9f62e`).  
> **License**: MIT | **Timestamp**: `2026-12-28T10:43:17.132Z`  
> **Learning ID**: `learn-github-xingkongliang-skills-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    
    // Reset roots if existing window has completely expired
    if now >= state.deadline_ms {
        state.roots.clear();
    }
    
    // Extend monotonic deadline
    state.deadline_ms = state.deadline_ms.max(now.saturating_add(duration_ms));
    
    let target_buf = target.to_path_buf();
    if !state.roots.iter().any(|r| target_buf.starts_with(r)) {
        state.roots.push(target_buf);
    }
}

#[derive(Debug, PartialEq, Eq)]
pub enum MuteVerdict {
    Live,       // Outside window: emit immediately
    SelfWrite,  // Inside window, matches internal write paths: suppress
    Foreign,    // Inside window, but touches distinct path: defer
}

pub fn evaluate_event_paths(paths: &[PathBuf]) -> MuteVerdict {
    let now = now_ms();
    let state = mute_guard().lock().unwrap();

    if now >= state.deadline_ms {
        return MuteVerdict::Live;
    }

    if !paths.is_empty() && paths.iter().all(|p| state.roots.iter().any(|r| p.starts_with(r))) {
        MuteVerdict::SelfWrite
    } else {
        MuteVerdict::Foreign
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Global boolean mute flag
static mut IS_MUTED: bool = false;

pub fn bad_sync(path: &Path) {
    unsafe { IS_MUTED = true; }
    std::fs::write(path.join("data.txt"), b"payload").unwrap();
    // BUG 1: Race conditions under concurrent threads.
    // BUG 2: Any genuine user edit on a different directory during this block is permanently discarded.
    // BUG 3: OS delivers FS notifications asynchronously with 10-500ms latency AFTER IS_MUTED becomes false.
    unsafe { IS_MUTED = false; }
}
```

**VERIFICATION METHOD**:
Property-based simulation:
1. Spawn background thread writing to `/path/internal/`.
2. Concurrently write to `/path/external/`.
3. Assert that `evaluate_event_paths` returns `MuteVerdict::SelfWrite` for internal paths, returns `MuteVerdict::Foreign` for external paths, and transitions to `MuteVerdict::Live` when `Instant` exceeds `deadline_ms`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T10:43:17.131Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798454597131",
    "title": "Bidirectional Echo-Suppression Fence for File-Watcher IPC Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingkongliang/skills-manager",
    "source_uri": "https://github.com/xingkongliang/skills-manager",
    "source_version": "HEAD",
    "content_hash": "164e73a8d8cadcd6d601805c98b80272c733d40b3f02b1015be4bb5c4e6792a3"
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
        "Harvested/verified timestamp recorded: 2026-12-28T10:43:17.131Z"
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
  "auth_token": "e8da9345cbdc67f0291583174ec83270ec73a338a4b5fd6420b9fcf6656f67ad"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
