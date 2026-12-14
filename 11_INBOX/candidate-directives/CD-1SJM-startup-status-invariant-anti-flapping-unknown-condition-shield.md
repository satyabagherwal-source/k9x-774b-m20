# Candidate Directive: [CD-1SJM] Startup Status Invariant: Anti-Flapping Unknown Condition Shield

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:45:12.512Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237912512",
    "title": "Startup Status Invariant: Anti-Flapping Unknown Condition Shield",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kong-kubernetes-ingress-controller-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b3feed55131398d46ba964b7bacb740cccd27d5531248979e8a6024be901c1de"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:45:12.512Z"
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
  "auth_token": "2302ad416414b9796ddc1fbec62eeade26b32b632d10e28f2fdfe9ad088901b2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
