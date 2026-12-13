# Candidate Directive: [CD-Z7UM] Single-Goroutine Event-Driven Lifecycle Watcher with Channel Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:55:31.799Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:55:31.799Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:31.966Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152131966",
    "title": "Single-Goroutine Event-Driven Lifecycle Watcher with Channel Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost-mattermost-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5267f78bfa144a373b2c76c226a7b0644960d44ce69e6001e90710c9f292bf40"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:31.966Z"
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
  "auth_token": "fe6d1c39baea887ae07a2f14fb8357b1fc2216bdb413376e2da03ee7ae01dcb3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
