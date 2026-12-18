# Candidate Directive: [CD-V85U] State Machine Terminal Control Flow Signal Isolation

<!-- PROVENANCE_START
{
  "source_repository": "meshery/meshery",
  "source_url": "https://github.com/meshery/meshery",
  "source_version": "3a80b755",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T10:38:45.522Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshery-meshery",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery/meshery](https://github.com/meshery/meshery) (Revision: `3a80b755`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T10:38:45.522Z`  
> **Learning ID**: `learn-github-meshery-meshery`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    // Unless EVERY state defines an "Exit" transition edge, this throws ErrUnsupportedTransition!
    nextState, err := sm.getNextState(eventType)
    if err != nil {
        return nil, err // Fails even though the action executed with total success
    }
    sm.CurrentState = nextState
    eventType = sm.States[nextState].Action.Execute(ctx, sm, payload)
}
```

**VERIFICATION METHOD**:
Assert machine state settlement when action handler emits `Exit`:
```go
func TestStateMachine_ExitTerminatesWithoutTransitionError(t *testing.T) {
	sm := newTestMachine()
	sm.States["REGISTERED"] = State{
		Action: &stubAction{execNext: Exit}, // Returns Exit on probe completion
	}
	event, err := sm.SendEvent(context.Background(), Register, nil)
	require.NoError(t, err, "Terminal Exit signal must not trigger transition lookup error")
	require.Equal(t, State("REGISTERED"), sm.CurrentState)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:38:45.522Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590325522",
    "title": "State Machine Terminal Control Flow Signal Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery/meshery",
    "source_uri": "https://github.com/meshery/meshery",
    "source_version": "HEAD",
    "content_hash": "1ce084bb09fa9982867dfb51564720e58f0d6b4c989a5d48aaf9c3349ac22bf5"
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:38:45.522Z"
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
  "auth_token": "55c87908bc2471538bbd08d9bebae174201edc1e5bf16cdacf3cddcdb0cb1a41"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
