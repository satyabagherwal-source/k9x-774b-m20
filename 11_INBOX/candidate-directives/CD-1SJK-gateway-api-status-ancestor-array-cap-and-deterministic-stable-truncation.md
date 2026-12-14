# Candidate Directive: [CD-1SJK] Gateway API Status Ancestor Array Cap and Deterministic Stable Truncation

<!-- PROVENANCE_START
{
  "source_repository": "kong-kubernetes-ingress-controller-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:45:08.160Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kong-kubernetes-ingress-controller-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kong-kubernetes-ingress-controller-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:45:08.160Z`  
> **Learning ID**: `LEARN-EVO-kong-kubernetes-ingress-controller-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:45:12.505Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237912505",
    "title": "Gateway API Status Ancestor Array Cap and Deterministic Stable Truncation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kong-kubernetes-ingress-controller-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4873cc0ac782a33fc72287f23f8a543f3f5f8d213bad8a5cf66438df05bc650d"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:45:12.507Z"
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
  "auth_token": "836e9dcf5229e9aaef17c613897be5b53fd30b12852a56894da6b5233b0bbe20"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
