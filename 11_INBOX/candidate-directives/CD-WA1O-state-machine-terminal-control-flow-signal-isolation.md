# Candidate Directive: [CD-WA1O] State Machine Terminal Control Flow Signal Isolation

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:39:34.417Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:39:34.417Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In an event-driven finite state machine (FSM), loop control flow termination signals (e.g., `Exit`, `Halt`, `Complete`) MUST be intercepted at the dispatch loop boundary and MUST NOT be forwarded to the state transition lookup table (`getNextState`) as ordinary domain transition events unless an explicit reflexive or terminal transition is registered for that event.

**WHY**:
When actions executed during a state transition complete successfully, they often return a control signal indicating that the processing chain has halted. If the state machine dispatcher treats this termination signal as a new input event and queries the transition graph, the lookup will fail with an "unsupported transition event" error (`meshery-server-1215`). This causes an action that succeeded (e.g., a successful health check or ping probe) to be reported as an engine failure, triggering spurious rollbacks or error alerts.

**WHEN TO APPLY**:
Any finite state machine or workflow orchestrator (Go, Rust, TypeScript) where an action handler can return next-event triggers back into the main dispatch evaluation loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from server/machines/models.go
func (sm *StateMachine) SendEvent(ctx context.Context, eventType EventType, payload any) (*events.Event, error) {
	sm.mu.Lock()
	defer sm.mu.Unlock()

	initialState := sm.CurrentState
	initialPreviousState := sm.PreviousState

	// INVARIANT: Loop condition MUST check both NoOp and Exit terminal markers.
	// Exit indicates immediate quiescence without state mutation.
	for eventType != NoOp && eventType != Exit {
		nextState, err := sm.getNextState(eventType)
		if err != nil {
			sm.Log.Error(err)
			return nil, err
		}

		sm.PreviousState = sm.CurrentState
		sm.CurrentState = nextState

		// Execute transition action
		if sm.States[sm.CurrentState].Action != nil {
			eventType = sm.States[sm.CurrentState].Action.Execute(ctx, sm, payload)
		} else {
			eventType = NoOp
		}
	}

	// Persist finalized state
	return sm.recordStateSettled(initialState, initialPreviousState)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blindly routing loop-control signals into state transition tables
for eventType != NoOp {
    // BUG: If Action.Execute returns 'Exit', getNextState("Exit") is invoked.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:39:34.620Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590374620",
    "title": "State Machine Terminal Control Flow Signal Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery-meshery-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "31263aa39260912c88b8a89dfbdacfbb61e48765cd73c44902c53a40886379c3"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:39:34.620Z"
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
  "auth_token": "c4fe2fdeef2d79d922aa449cdbbd787bed95c6ecb528ea65dafd9ca11f9b4aef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
