# Candidate Directive: [CD-YS8E] Startup Status Invariant: Anti-Flapping Unknown Condition Shield

<!-- PROVENANCE_START
{
  "source_repository": "Kong/kubernetes-ingress-controller",
  "source_url": "https://github.com/Kong/kubernetes-ingress-controller",
  "source_version": "57746563",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T08:42:52.142Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kong-kubernetes-ingress-controller",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kong/kubernetes-ingress-controller](https://github.com/Kong/kubernetes-ingress-controller) (Revision: `57746563`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T08:42:52.142Z`  
> **Learning ID**: `learn-github-kong-kubernetes-ingress-controller`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When initializing or restarting a controller, reconcilers MUST NOT overwrite an existing terminal or functional condition status (such as `Programmed=True` or `Programmed=False/Reason=Invalid`) with an interim status (`Status=False/Reason=Pending` or `Status=Unknown`) solely because local caches or dataplane synch loops have not completed their first run.

**WHY**: During rolling updates or pod restarts, an outgoing controller pod leaves valid `Programmed=True` statuses in etcd. If a newly started controller issues optimistic updates to `Programmed=Pending` before the data plane sync finishes, downstream consumers (such as continuous delivery operators, Canary operators, or monitoring tools) read false downtime states. Furthermore, mutating status back and forth creates severe write amplification and triggers API server request rate-limiting.

**WHEN TO APPLY**: In all Kubernetes controller reconciliation loops managing CRDs where `.status.conditions` reflects downstream translation/configuration state (`Ingress`, `KongUpstreamPolicy`, `HTTPRoute`).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package conditions

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"github.com/samber/lo"
)

type ConfigurationStatus int
const (
	ConfigurationStatusUnknown ConfigurationStatus = iota
	ConfigurationStatusSucceeded
	ConfigurationStatusFailed
)

const ConditionTypeProgrammed = "Programmed"

func EnsureProgrammedConditionSafe(
	status ConfigurationStatus,
	generation int64,
	conditions []metav1.Condition,
) ([]metav1.Condition, bool) {
	var (
		condStatus  metav1.ConditionStatus
		reason      string
		message     string
	)

	switch status {
	case ConfigurationStatusSucceeded:
		condStatus = metav1.ConditionTrue
		reason = "Programmed"
		message = "Object was successfully configured in Kong."
	case ConfigurationStatusFailed:
		condStatus = metav1.ConditionFalse
		reason = "Invalid"
		message = "Object failed to be configured in Kong."
	case ConfigurationStatusUnknown:
		condStatus = metav1.ConditionFalse
		reason = "Pending"
		message = "Object is pending configuration in Kong."
	}

	desired := metav1.Condition{
		Type:               ConditionTypeProgrammed,
		Status:             condStatus,
		ObservedGeneration: generation,
		LastTransitionTime: metav1.Now(),
		Reason:             reason,
		Message:            message,
	}

	idx := lo.IndexOfAny(conditions, func(c metav1.Condition) bool {
		return c.Type == ConditionTypeProgrammed
	})

	if idx != -1 {
		existing := conditions[idx]
		// Invariant: Do not downgrade an existing condition to Pending/Unknown on boot
		if status == ConfigurationStatusUnknown {
			return conditions, false
		}
		// Invariant: If fields match, skip to avoid touching LastTransitionTime
		if existing.Status == desired.Status &&
			existing.Reason == desired.Reason &&
			existing.ObservedGeneration == desired.ObservedGeneration {
			return conditions, false
		}
		conditions[idx] = desired
		return conditions, true
	}

	conditions = append(conditions, desired)
	return conditions, true
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Unconditionally resetting status to Pending on reconciler startup
func ReconcileBootStatusUnsafe(obj *MyCRD) {
	// Directly overwrites existing Succeeded state on every cold start
	obj.Status.Conditions = []metav1.Condition{{
		Type:               "Programmed",
		Status:             metav1.ConditionFalse,
		Reason:             "Pending",
		LastTransitionTime: metav1.Now(),
	}}
}
```

**VERIFICATION METHOD**:
Verify using an envtest harness asserting that an existing condition with `Status: ConditionTrue` is not modified when `EnsureProgrammedConditionSafe` is evaluated with `ConfigurationStatusUnknown`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:42:52.141Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237772141",
    "title": "Startup Status Invariant: Anti-Flapping Unknown Condition Shield",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kong/kubernetes-ingress-controller",
    "source_uri": "https://github.com/Kong/kubernetes-ingress-controller",
    "source_version": "HEAD",
    "content_hash": "78dd57db61ff6537eab72bf21965b82bfa7940a21d1c94081cef941e21fa1c09"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:42:52.141Z"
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
  "auth_token": "9911da13380d05ea96c13fe90760d5e20490caaf8a906da8724d115b9da559d3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
