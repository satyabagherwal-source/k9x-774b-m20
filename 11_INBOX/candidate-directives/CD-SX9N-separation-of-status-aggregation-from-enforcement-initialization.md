# Candidate Directive: [CD-SX9N] Separation of Status Aggregation From Enforcement Initialization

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
A modular distributed controller supporting a composite operational flag (e.g., `--operation=webhook|audit|status`) MUST NOT couple the initialization of heavy domain engines (such as policy evaluation engines, OPA runtimes, or CEL compilers) to sub-modes that strictly aggregate, project, or read metadata. Engine initializations MUST be gated by dedicated predicates that check for active enforcement points.

**WHY**:
Binding engine initialization to generic operation checks causes control planes running in lightweight status-aggregation or read-only modes to crash with configuration validation errors (e.g., `must specify at least one enforcement point`). This forces pods into `CrashLoopBackOff`, creates unnecessary memory overhead, and starts unused watchers that can leak client connections.

**WHEN TO APPLY**:
Apply to multi-purpose daemons, Kubernetes controllers, and microservices where a single binary acts as a webhook server, background scanner, status reporter, or migration runner depending on startup flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package operations

type Operation string

const (
	OperationWebhook  Operation = "webhook"
	OperationAudit    Operation = "audit"
	OperationStatus   Operation = "status"
	OperationGenerate Operation = "generate"
)

type Manager struct {
	assignedOps map[Operation]struct{}
}

func (m *Manager) NeedsPolicyEngine() bool {
	// Policy evaluation engine is strictly required only if validating admissions or running audits
	return m.IsAssigned(OperationWebhook) || m.IsAssigned(OperationAudit)
}

func (m *Manager) NeedsStatusAggregation() bool {
	return m.IsAssigned(OperationStatus)
}

func (m *Manager) IsAssigned(op Operation) bool {
	_, ok := m.assignedOps[op]
	return ok
}

// Controller Setup:
func SetupControllers(mgr manager.Manager, ops *Manager) error {
	if ops.NeedsPolicyEngine() {
		engineClient, err := initializeConstraintClient(ops)
		if err != nil {
			return fmt.Errorf("initializing policy client: %w", err)
		}
		if err := registerEvaluationControllers(mgr, engineClient); err != nil {
			return err

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T06:29:24.200Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798525764200",
    "title": "Separation of Status Aggregation From Enforcement Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent-gatekeeper-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "efb6beafdebd51ace54c17a0fee4377843be4f759276bbae6f43f9715ab3bc33"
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
        "Harvested/verified timestamp recorded: 2026-12-29T06:29:24.200Z"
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
  "auth_token": "5e910114a2bf1d656f8c072bf384a9104e26701edbe9e79f097f88787de629a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
