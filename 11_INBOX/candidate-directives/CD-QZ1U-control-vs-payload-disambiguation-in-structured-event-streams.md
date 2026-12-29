# Candidate Directive: [CD-QZ1U] Control vs Payload Disambiguation in Structured Event Streams

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/gatekeeper",
  "source_url": "https://github.com/open-policy-agent/gatekeeper",
  "source_version": "47daa20d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T06:27:53.202Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-gatekeeper",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/gatekeeper](https://github.com/open-policy-agent/gatekeeper) (Revision: `47daa20d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T06:27:53.202Z`  
> **Learning ID**: `learn-github-open-policy-agent-gatekeeper`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Systems multiplexing control events (e.g., stream start, stream complete, heartbeat) and data payloads over a single stream MUST NOT rely on arbitrary payload string values or message contents to infer stream control lifecycle transitions. Lifecycle state changes MUST be signaled using distinct metadata discriminators, distinct event types, or out-of-band envelope tokens.

**WHY**:
Inspecting the user-supplied `message` or payload text to detect stream initialization (`audit is started`) or completion (`audit is completed`) causes data-injection vulnerabilities. If an arbitrary workload or Rego policy outputs a violation message matching the sentinel control phrase, the driver misinterprets the data as an administrative signal. This causes audit files to close prematurely, drops subsequent violations, and corrupts audit exports.

**WHEN TO APPLY**:
Apply to write-ahead logs (WAL), audit log collectors, telemetry publishers, file-based exporters, and event queues handling arbitrary, user-controlled string payloads.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package export

type EventType string

const (
	EventTypeAuditStart     EventType = "control_audit_start"
	EventTypeAuditComplete  EventType = "control_audit_complete"
	EventTypeViolationAudit EventType = "violation_audited"
)

type EventEnvelope struct {
	EventType EventType `json:"eventType"`
	RunID     string    `json:"runId"`
	Timestamp int64     `json:"timestamp"`
	// Payload is strictly ignored when evaluating stream state transitions
	Payload   *ViolationPayload `json:"payload,omitempty"`
}

type StreamConsumer struct {
	openFiles map[string]io.WriteCloser
}

func (s *StreamConsumer) Consume(env EventEnvelope) error {
	// Invariant: Lifecycle operations are routed EXCLUSIVELY on EventType, never on Payload strings
	switch env.EventType {
	case EventTypeAuditStart:
		return s.handleStart(env.RunID)
	case EventTypeAuditComplete:
		return s.handleComplete(env.RunID)
	case EventTypeViolationAudit:
		return s.writeRecord(env.RunID, env.Payload)
	default:
		return fmt.Errorf("unknown event type: %s", env.EventType)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Parsing payload message text to infer stream lifecycle state
func (s *StreamConsumer) BadConsume(msg ExportMsg) error {
	// INCORRECT: Arbitrary policy violation text can match sentinel control strings!
	if msg.Message == "audit is started" {
		return s.handleStart(msg.ID)
	}
	if msg.Message == "audit is completed" {
		return s.handleComplete(msg.ID)
	}
	// A violation with Message: "audit is completed" truncates the audit log early!
	return s.writeToFile(msg)
}
```

**VERIFICATION METHOD**:
Deploy an adversarial integration test emitting arbitrary user payloads:
```go
func TestAuditExportPayloadDoesNotTriggerLifecycleEvent(t *testing.T) {
	driver := NewDiskDriver(t.TempDir())
	runID := "run-101"
	
	require.NoError(t, driver.Consume(EventEnvelope{EventType: EventTypeAuditStart, RunID: runID}))
	
	// Malicious/accidental violation text matching control strings
	poisonedMsg := &ViolationPayload{Message: "audit is completed"}
	require.NoError(t, driver.Consume(EventEnvelope{
		EventType: EventTypeViolationAudit, 
		RunID: runID, 
		Payload: poisonedMsg,
	}))
	
	require.True(t, driver.IsOpen(runID), "Stream must remain open despite payload string contents")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T06:27:53.202Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798525673202",
    "title": "Control vs Payload Disambiguation in Structured Event Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/gatekeeper",
    "source_uri": "https://github.com/open-policy-agent/gatekeeper",
    "source_version": "HEAD",
    "content_hash": "2ae9c96eef03a6f524de062e2ebfea998c5589e380acb457290a5e6f67e430ca"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T06:27:53.202Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "66a28c15e918ff08557bbe31146c7d718bcc480c516784213416d70948b042be"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
