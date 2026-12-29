# Candidate Directive: [CD-QZ1T] Separation of Status Aggregation From Enforcement Initialization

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
		}
	}

	if ops.NeedsStatusAggregation() {
		if err := registerStatusAggregators(mgr); err != nil {
			return fmt.Errorf("registering status aggregators: %w", err)
		}
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Merging read/aggregate modes with core execution needs
func HasValidationOperations(ops []string) bool {
	for _, op := range ops {
		// INCORRECT: Treating status aggregation as requiring full validation runtime
		if op == "audit" || op == "webhook" || op == "status" {
			return true
		}
	}
	return false
}

func Setup(ops []string) {
	if HasValidationOperations(ops) {
		// Crashes when running `--operation=status` because client requires enforcement points
		client := frameworks.NewClient(configWithNoEnforcementPoints) 
		registerControllers(client)
	}
}
```

**VERIFICATION METHOD**:
Verify with a matrix unit test testing all single-flag operations:
```go
func TestStatusOnlyStartupDoesNotInitializeConstraintClient(t *testing.T) {
	mgr := operations.NewManager(operations.OperationStatus)
	require.False(t, mgr.NeedsPolicyEngine(), "Status-only operation must not require policy client")
	require.True(t, mgr.NeedsStatusAggregation(), "Status-only operation must require status aggregation")
	
	err := setupControllers(fakeManager{}, mgr)
	require.NoError(t, err, "Status-only setup must succeed without client initialization")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T06:27:53.199Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798525673199",
    "title": "Separation of Status Aggregation From Enforcement Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/gatekeeper",
    "source_uri": "https://github.com/open-policy-agent/gatekeeper",
    "source_version": "HEAD",
    "content_hash": "4e4aa71ead28de3812013a4eb8f75f2fe13692d0d1274e65f1fa023f966d3aee"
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
        "Harvested/verified timestamp recorded: 2026-12-29T06:27:53.199Z"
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
  "auth_token": "13f0ad2e32c1a5703a88a9aa9a8896b59bd2e2acb03b10c5f4e672f25cd0c8b0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
