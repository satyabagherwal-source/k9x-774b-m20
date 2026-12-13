# Candidate Directive: [CD-YXVH] Single-Goroutine Event-Driven Lifecycle Watcher with Channel Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "eafd89bc",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T08:55:19.037Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `eafd89bc`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T08:55:19.037Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Subsystem lifecycle management (Start, Stop, Health Check, Restart) for stateful external clients (Elasticsearch, Kafka, Database pools) MUST be confined to a single dedicated controller goroutine executing a discrete state machine. State mutations MUST NEVER be executed directly inside configuration or license update callbacks. External triggers MUST be passed via single-capacity non-blocking channels (`chan struct{}, 1`) paired with atomic memory flags.

**WHY**: Firing `client.Stop()` and `client.Start()` directly within dynamic configuration listeners causes concurrent invocation races, connection pool starvation, partial client initialization, and deadlocks if a config update arrives while an engine start is blocking on network I/O.

**WHEN TO APPLY**: Go-based services managing external stateful drivers where dynamic reconfiguration, live license switches, or intermittent network partitions necessitate zero-downtime client reconstruction.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Go: Single-Goroutine State Machine Watcher with Non-Blocking Signaling
type ClientWatcher struct {
    client       ExternalClient
    mu           sync.Mutex
    cancel       context.CancelFunc
    done         chan struct{}
    notifyCh     chan struct{} // Must be buffered(1)
    forceRestart int32         // 1 = stop client before next cycle
}

func (w *ClientWatcher) TriggerRestart() {
    if w == nil {
        return
    }
    atomic.StoreInt32(&w.forceRestart, 1)
    w.Wake()
}

func (w *ClientWatcher) Wake() {
    if w == nil {
        return
    }
    w.mu.Lock()
    ch := w.notifyCh
    w.mu.Unlock()
    if ch != nil {
        select {
        case ch <- struct{}{}:
        default: // Channel full; event already queued, non-blocking exit
        }
    }
}

func (w *ClientWatcher) Run(ctx context.Context, notifyCh <-chan struct{}) {
    timer := time.NewTimer(0)
    defer timer.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-notifyCh:
            timer.Reset(0)
            continue
        case <-timer.C:
        }

        // Apply atomic force-restart request safely inside owner goroutine
        if atomic.CompareAndSwapInt32(&w.forceRestart, 1, 0) {
            if w.client.IsActive() {
                _ = w.client.Stop()
            }
        }

        if !w.client.IsEnabled() {
            if w.client.IsActive() {
                _ = w.client.Stop()
            }
            continue // Parked until next notifyCh wake
        }

        if !w.client.IsActive() {
            if err := w.client.Start(ctx); err != nil {
                timer.Reset(15 * time.Second) // Exponential backoff in production
                continue
            }
        }
        timer.Reset(60 * time.Second) // Periodic health check
    }
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Calling lifecycle mutation methods directly inside callbacks
func (ps *Service) OnConfigChange(oldCfg, newCfg *Config) {
    if oldCfg.URL != newCfg.URL {
        // RACE CONDITION & DEADLOCK HAZARD:
        // Direct teardown and restart on the caller's goroutine blocks the entire
        // config broadcast bus and races against ongoing background health-checks.
        ps.client.Stop()
        ps.client.Start() 
    }
}
```

**VERIFICATION METHOD**: Concurrently invoke `TriggerRestart()` and `Wake()` in parallel goroutines under `go test -race` while verifying that `client.Start()` and `client.Stop()` are never called concurrently and no goroutine leaks occur.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:19.037Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152119037",
    "title": "Single-Goroutine Event-Driven Lifecycle Watcher with Channel Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "14bfa121807f9e47697ee3b8679b2cd1260f9cae3ac91f787674047f9797c933"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:19.037Z"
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
  "auth_token": "ad3d53e69722dd8bced37db70fa63e6b4de5d42bedf381c3fa974a6c922d10ad"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
