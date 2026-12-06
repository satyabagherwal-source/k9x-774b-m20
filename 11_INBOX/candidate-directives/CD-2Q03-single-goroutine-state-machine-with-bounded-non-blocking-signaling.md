# Candidate Directive: [CD-2Q03] Single-Goroutine State Machine with Bounded Non-Blocking Signaling

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "76bbbec2",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T09:56:32.931Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `76bbbec2`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T09:56:32.931Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Long-running platform service lifecycles (connect, health-check, exponential backoff, park, disconnect) MUST be managed by a single dedicated background goroutine. All state transitions, timers, and external restart triggers MUST be funneled into that goroutine via atomic flags and bounded non-blocking notification channels (`make(chan struct{}, 1)`). Public helper methods MUST never mutate driver state directly.

**WHY**:
Concurrent goroutines calling `Start()`, `Stop()`, and `UpdateConfig()` directly on underlying drivers (e.g., Elasticsearch, LDAP, Microservices) trigger Time-Of-Check to Time-Of-Use (TOCTOU) race conditions, deadlocks in network clients, and leaked goroutines with runaway reconnection timers.

**WHEN TO APPLY**:
Subsystems maintaining stateful TCP/HTTP client connections requiring automatic reconnection, backoff, and runtime re-configuration.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/platform/searchengine_watcher.go
type searchEngineWatcher struct {
    ps           *PlatformService
    engine       searchengine.SearchEngineInterface
    mu           sync.Mutex
    cancel       context.CancelFunc
    done         chan struct{}
    notifyCh     chan struct{} // buffered(1), non-blocking wake signal
    forceRestart int32         // atomic: 1 = stop engine before next evaluation
}

func (w *searchEngineWatcher) reevaluate() {
    if w == nil {
        return
    }
    w.mu.Lock()
    ch := w.notifyCh
    w.mu.Unlock()

    if ch != nil {
        select {
        case ch <- struct{}{}: // Non-blocking write: if channel full, signal already pending
        default:
        }
    }
}

func (w *searchEngineWatcher) requestRestart() {
    if w == nil {
        return
    }
    atomic.StoreInt32(&w.forceRestart, 1)
    w.reevaluate()
}

func (w *searchEngineWatcher) run(ctx context.Context, notifyCh <-chan struct{}) {
    // Entire state machine runs synchronously here: no mutexes required during evaluation
    s := &watcherLoopState{backoff: searchEngineRetryInitial}
    timer := time.NewTimer(0)
    defer timer.Stop()

    for {
        if !w.waitForEvent(ctx, timer, notifyCh, s) {
            return
        }
        w.applyForceRestart() // Handles atomic flag safely inside the manager goroutine
        if w.parkIfDisabled(timer) {
            continue
        }
        if w.startIfInactive(ctx, timer, s) {
            continue
        }
        w.healthCheck(rctx, timer, s)
    }
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Mutating state directly across arbitrary goroutines creates races
func (ps *PlatformService) UpdateESConfig(newCfg *model.Config) {
    go func() {
        // Race: Another thread could call Stop() while Start() is half-way through handshaking
        ps.SearchEngine.ElasticsearchEngine.Stop()
        ps.SearchEngine.ElasticsearchEngine.Start()
    }()
}
```

**VERIFICATION METHOD**:
Run the Go race detector (`go test -race ./server/channels/app/platform/...`) while simulating 100 concurrent calls to `SearchEngineConnectionTested`, `requestRestart`, and `StopSearchEngine`. The test must complete with 0 data races reported.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:56:32.928Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796550992928",
    "title": "Single-Goroutine State Machine with Bounded Non-Blocking Signaling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "a8ca970d38f1a9dfe0a6a07bde6df9b6f5c43a8fb30787bc1ede6c939350f7e1"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:56:32.928Z"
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
  "auth_token": "53bd2c51c91d89bbf51437dc0b9a10c61d7b25ea238ef2ceeddecbd51edfecf2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
