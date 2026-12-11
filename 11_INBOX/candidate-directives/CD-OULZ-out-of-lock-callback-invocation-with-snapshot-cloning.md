# Candidate Directive: [CD-OULZ] Out-of-Lock Callback Invocation with Snapshot Cloning

<!-- PROVENANCE_START
{
  "source_repository": "nats-io/nats.go",
  "source_url": "https://github.com/nats-io/nats.go",
  "source_version": "9668b88d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T09:12:07.415Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nats-io-nats-go",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io/nats.go](https://github.com/nats-io/nats.go) (Revision: `9668b88d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:07.415Z`  
> **Learning ID**: `learn-github-nats-io-nats-go`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Shared connection-level hooks, multiplexers, and lifecycle event registries MUST clone their internal callback/listener slices under lock, release the mutex immediately, and dispatch downstream callbacks strictly out-of-lock. The callback handler MUST NOT hold locks that could be re-acquired during callback execution.

**WHY**:
In event-driven networking libraries, consumer callbacks frequently make subsequent calls back into the parent client (e.g., calling `conn.Close()`, `service.Stop()`, or registering/unregistering hooks). Holding an internal registry lock while calling user-supplied handlers or child lifecycle methods guarantees an immediate deadlock or lock-inversion hazard.

**WHEN TO APPLY**:
Any connection lifecycle manager, asynchronous error handler, or event multiplexer maintaining dynamic listener lists across shared connections.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
type connHooks struct {
	services   []*service
	prevClosed nats.ConnHandler
	prevErr    nats.ErrHandler
}

func (h *connHooks) asyncErr(c *nats.Conn, sub *nats.Subscription, err error) {
	hooks.Lock()
	// Create a shallow copy of the registered services under lock
	services := slices.Clone(h.services)
	hooks.Unlock()

	// Dispatch callbacks outside the lock to prevent re-entrant deadlock
	for _, s := range services {
		s.handleAsyncErr(sub, err)
	}
	if h.prevErr != nil {
		h.prevErr(c, sub, err)
	}
}

func (h *connHooks) connClosed(c *nats.Conn) {
	hooks.Lock()
	services := h.services
	h.services = nil // Invalidate state under lock
	if hooks.conns[c] == h {
		delete(hooks.conns, c)
	}
	hooks.Unlock()

	// Service stops may call back into unregisterService; safe because lock is released
	for _, s := range services {
		s.Stop()
	}
	if h.prevClosed != nil {
		h.prevClosed(c)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Calling arbitrary callbacks while holding global or struct mutex.
func (h *connHooks) connClosedDeadlock(c *nats.Conn) {
	hooks.Lock()
	defer hooks.Unlock()
	for _, s := range h.services {
		// If s.Stop() attempts to invoke unregisterService(),
		// unregisterService will attempt to acquire hooks.Lock() -> SYSTEM DEADLOCK!
		s.Stop()
	}
}
```

**VERIFICATION METHOD**:
Configure a service mock whose `handleAsyncErr` or `Stop` callback synchronously calls `unregisterService` or `conn.Close`. Run under `-race` with a 2-second timeout test harness. Ensure no deadlocks occur and goroutine dump confirms zero blocked mutex acquisitions.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:12:07.415Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980327415",
    "title": "Out-of-Lock Callback Invocation with Snapshot Cloning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nats-io/nats.go",
    "source_uri": "https://github.com/nats-io/nats.go",
    "source_version": "HEAD",
    "content_hash": "80804856d93715e073c8f642b5e0128ea7d8b3139941836f8fa67ee0b4225500"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:12:07.415Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "5c5259c86f2c9301bc9349d1cb0d543f9efd663a112918d9703caa88ca5d282a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
