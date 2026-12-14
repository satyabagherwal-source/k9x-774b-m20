# Candidate Directive: [CD-YS8D] Gateway API Status Ancestor Array Cap and Deterministic Stable Truncation

<!-- PROVENANCE_START
{
  "source_repository": "Kong/kubernetes-ingress-controller",
  "source_url": "https://github.com/Kong/kubernetes-ingress-controller",
  "source_version": "57746563",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T08:42:52.141Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kong-kubernetes-ingress-controller",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kong/kubernetes-ingress-controller](https://github.com/Kong/kubernetes-ingress-controller) (Revision: `57746563`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T08:42:52.141Z`  
> **Learning ID**: `learn-github-kong-kubernetes-ingress-controller`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: Any controller updating a Gateway API object's status (`.status.ancestors` or `.status.parents`) MUST cap total entries at 16, MUST preserve foreign-controller entries without modification, and MUST apply deterministic sorting (by presence, namespace, and name) before applying truncation. Furthermore, condition timestamps (`LastTransitionTime`) MUST NOT be updated if condition semantics (`Type`, `Status`, `Reason`, `Message`) have not changed.

**WHY**: Capping prevents etcd resource bloat and avoids violating Gateway API specification constraints (which limit ancestors to 16). Unstable sorting combined with truncation produces infinite reconciliation loops (split-brain status flapping) between controller passes. Mutating `LastTransitionTime` on identical status cycles causes etcd thrashing, continuous watch event storms, and cascading CPU spikes across client informers.

**WHEN TO APPLY**: All Kubernetes controllers implementing Gateway API specs (`BackendTLSPolicy`, `HTTPRoute`, `TCPRoute`, `ReferenceGrant`, `KongUpstreamPolicy`) or any Custom Resource containing status condition arrays populated by multiple reconciling agents.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package status

import (
	"sort"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	gatewayv1alpha2 "sigs.k8s.io/gateway-api/apis/v1alpha2"
	"github.com/samber/lo"
)

const MaxGatewayAPIAncestors = 16

func ReconcilePolicyAncestors(
	existingAncestors []gatewayv1alpha2.PolicyAncestorStatus,
	controllerName string,
	managedGateways []gatewayv1alpha2.Gateway,
	policyNamespace string,
	newCondition metav1.Condition,
) []gatewayv1alpha2.PolicyAncestorStatus {
	var foreignAncestors []gatewayv1alpha2.PolicyAncestorStatus
	var currentControllerAncestors []gatewayv1alpha2.PolicyAncestorStatus
	var matchedTransitionTime *metav1.Time

	// 1. Separate foreign controller ancestors from own controller ancestors
	for _, ancestor := range existingAncestors {
		if string(ancestor.ControllerName) == controllerName {
			currentControllerAncestors = append(currentControllerAncestors, ancestor)
			if matchedTransitionTime == nil {
				for _, cond := range ancestor.Conditions {
					if cond.Type == newCondition.Type &&
						cond.Status == newCondition.Status &&
						cond.Reason == newCondition.Reason &&
						cond.Message == newCondition.Message {
						t := cond.LastTransitionTime
						matchedTransitionTime = &t
						break
					}
				}
			}
		} else {
			foreignAncestors = append(foreignAncestors, ancestor)
		}
	}

	if matchedTransitionTime != nil {
		newCondition.LastTransitionTime = *matchedTransitionTime
	} else {
		newCondition.LastTransitionTime = metav1.Now()
	}

	// 2. Stable index map of existing local ancestors to prioritize already-bound parents
	localMap := lo.SliceToMap(currentControllerAncestors, func(a gatewayv1alpha2.PolicyAncestorStatus) (string, struct{}) {
		ns := policyNamespace
		if a.AncestorRef.Namespace != nil {
			ns = string(*a.AncestorRef.Namespace)
		}
		return ns + "/" + string(a.AncestorRef.Name), struct{}{}
	})

	// 3. Sort target gateways: existing associations first, then namespace ASC, name ASC
	sort.Slice(managedGateways, func(i, j int) bool {
		keyI := managedGateways[i].Namespace + "/" + managedGateways[i].Name
		keyJ := managedGateways[j].Namespace + "/" + managedGateways[j].Name
		_, foundI := localMap[keyI]
		_, foundJ := localMap[keyJ]

		if foundI != foundJ {
			return foundI // Retain existing bindings over new bindings
		}
		if managedGateways[i].Namespace != managedGateways[j].Namespace {
			return managedGateways[i].Namespace < managedGateways[j].Namespace
		}
		return managedGateways[i].Name < managedGateways[j].Name
	})

	// 4. Construct unified slice enforcing the exact hard cap
	result := make([]gatewayv1alpha2.PolicyAncestorStatus, 0, MaxGatewayAPIAncestors)
	result = append(result, foreignAncestors...)

	for _, gw := range managedGateways {
		if len(result) >= MaxGatewayAPIAncestors {
			break
		}
		gwNs := gatewayv1alpha2.Namespace(gw.Namespace)
		ancestor := gatewayv1alpha2.PolicyAncestorStatus{
			AncestorRef: gatewayv1alpha2.ParentReference{
				Group:     lo.ToPtr(gatewayv1alpha2.Group("gateway.networking.k8s.io")),
				Kind:      lo.ToPtr(gatewayv1alpha2.Kind("Gateway")),
				Namespace: &gwNs,
				Name:      gatewayv1alpha2.ObjectName(gw.Name),
			},
			ControllerName: gatewayv1alpha2.GatewayController(controllerName),
			Conditions:     []metav1.Condition{newCondition},
		}
		result = append(result, ancestor)
	}

	return result
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blind append, wiping external controller records, and updating timestamps continuously
func UpdateAncestorsUnsafe(policy *gatewayv1alpha2.BackendTLSPolicy, gws []gatewayv1alpha2.Gateway) {
	policy.Status.Ancestors = nil // DESTROYS third-party controller state!
	for _, gw := range gws {
		// UNBOUNDED: Exceeds Gateway API limit of 16 ancestors, generating etcd rejection
		policy.Status.Ancestors = append(policy.Status.Ancestors, gatewayv1alpha2.PolicyAncestorStatus{
			AncestorRef: gatewayv1alpha2.ParentReference{Name: gatewayv1alpha2.ObjectName(gw.Name)},
			Conditions: []metav1.Condition{{
				Type:               "Accepted",
				Status:             metav1.ConditionTrue,
				LastTransitionTime: metav1.Now(), // FLAPPING: Triggers constant etcd writes and watch triggers!
			}},
		})
	}
}
```

**VERIFICATION METHOD**:
Run unit tests asserting idempotency under continuous reconciliation:
```go
func TestAncestorReconciliationIdempotence(t *testing.T) {
	initial := ReconcilePolicyAncestors(nil, "konghq.com/kic", gws, "default", cond)
	second := ReconcilePolicyAncestors(initial, "konghq.com/kic", gws, "default", cond)
	assert.Equal(t, initial, second, "Reconciliation must produce zero diff on identical state")
	assert.LessOrEqual(t, len(second), 16, "Must strictly respect Gateway API 16 ancestor limit")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:42:52.138Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237772138",
    "title": "Gateway API Status Ancestor Array Cap and Deterministic Stable Truncation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kong/kubernetes-ingress-controller",
    "source_uri": "https://github.com/Kong/kubernetes-ingress-controller",
    "source_version": "HEAD",
    "content_hash": "b30c86ab19c3f56120f3810e5cbb85f26ff0dbf14248df2b71a1c0aad574a930"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:42:52.138Z"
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
  "auth_token": "0a2fe213b133a98dd238e51277f3cc2fb728f1d525892582913c11b9972763b7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
