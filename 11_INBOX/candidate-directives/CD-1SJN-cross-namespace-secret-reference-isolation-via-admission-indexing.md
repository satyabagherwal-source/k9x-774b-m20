# Candidate Directive: [CD-1SJN] Cross-Namespace Secret Reference Isolation via Admission Indexing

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
**RULE**: An admission validation webhook validating credentials or TLS secrets MUST enforce that referenced `Secret` objects exist within the same namespace as the referencing parent CRD unless governed by an explicit cross-namespace delegation primitive (such as `ReferenceGrant`). The validation index MUST use composite namespacing (`namespace/secretName`) and MUST exclude pending-update resources to prevent cross-tenant collision traps.

**WHY**: If a controller resolves credential secrets across namespaces without validating boundaries, a non-privileged user in namespace `tenant-b` could craft a `KongConsumer` referencing a `Secret` in namespace `tenant-a`. This can leak API keys, basic-auth tokens, or OAuth secrets into unauthorized routing contexts.

**WHEN TO APPLY**: In all Kubernetes admission controllers, mutating webhooks, and validation handlers handling secret references in multi-tenant clusters.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package validation

import (
	"context"
	"fmt"
	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	"sigs.k8s.io/controller-runtime/pkg/client"
	configurationv1 "github.com/kong/kubernetes-configuration/v2/api/configuration/v1"
)

type CredentialIndex map[string]string // key: credential-unique-hash, val: consumer-namespaced-name

func ValidateCredentialIsolation(
	ctx context.Context,
	c client.Client,
	consumer *configurationv1.KongConsumer,
	ignoredSecrets map[string]map[string]struct{},
	index CredentialIndex,
) error {
	for _, secName := range consumer.Credentials {
		// 1. Check if the secret is deliberately excluded (e.g. concurrent mutation pipeline)
		if nsSecrets, ok := ignoredSecrets[consumer.Namespace]; ok {
			if _, ignored := nsSecrets[secName]; ignored {
				continue
			}
		}

		// 2. Bound lookup strictly to consumer.Namespace
		var secret corev1.Secret
		err := c.Get(ctx, client.ObjectKey{
			Namespace: consumer.Namespace,
			Name:      secName,
		}, &secret)
		if err != nil {
			if apierrors.IsNotFound(err) {
				continue // Dangling refs handled by downstream diagnostics
			}
			return fmt.Errorf("failed fetching credential secret: %w", err)
		}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:45:12.514Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237912514",
    "title": "Cross-Namespace Secret Reference Isolation via Admission Indexing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kong-kubernetes-ingress-controller-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "642ff52f916ba6f0688e54225d2cca4efa96951bfb3fe82904421334c4194465"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:45:12.514Z"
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
  "auth_token": "96b208737fec3734eb0f4cf1a6ef491cbea2105f64891df4192897f83f04cb58"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
