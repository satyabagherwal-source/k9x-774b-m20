# Candidate Directive: [CD-SX9O] Control vs Payload Disambiguation in Structured Event Streams

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent-gatekeeper-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T06:29:23.975Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-policy-agent-gatekeeper-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent-gatekeeper-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T06:29:23.975Z`  
> **Learning ID**: `LEARN-EVO-open-policy-agent-gatekeeper-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T06:29:24.204Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798525764204",
    "title": "Control vs Payload Disambiguation in Structured Event Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent-gatekeeper-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "09f8ffc56f0f14ed80902b3dcb7f838b2d7561356cde0dff8ec51ee83d1b040f"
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
        "Harvested/verified timestamp recorded: 2026-12-29T06:29:24.204Z"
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
  "auth_token": "e84e0e258734e1b8ae80dff8bff4d64811c6547a0da395e8708cf8d59a6f7588"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
