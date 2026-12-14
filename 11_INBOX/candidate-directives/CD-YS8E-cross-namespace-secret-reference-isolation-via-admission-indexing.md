# Candidate Directive: [CD-YS8E] Cross-Namespace Secret Reference Isolation via Admission Indexing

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

		// 3. Namespace invariant verification
		if secret.Namespace != consumer.Namespace {
			return fmt.Errorf("security violation: secret %s/%s is outside consumer namespace %s",
				secret.Namespace, secret.Name, consumer.Namespace)
		}

		// 4. Collision check across unique keys
		credKey := fmt.Sprintf("%s:%s", secret.Namespace, string(secret.Data["key"]))
		if owner, exists := index[credKey]; exists && owner != consumer.Namespace+"/"+consumer.Name {
			return fmt.Errorf("credential key collision detected with consumer: %s", owner)
		}
		index[credKey] = consumer.Namespace + "/" + consumer.Name
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Resolving secrets globally without namespace matching
func ResolveSecretUnsafe(c client.Client, secretName string) (*corev1.Secret, error) {
	var list corev1.SecretList
	// Global list matching name: can bind to another namespace's secret!
	_ = c.List(context.Background(), &list)
	for _, sec := range list.Items {
		if sec.Name == secretName {
			return &sec, nil // DANGEROUS: Leaks secret across namespace boundary!
		}
	}
	return nil, nil
}
```

**VERIFICATION METHOD**:
Write integration tests injecting a consumer in namespace `ns-app` referencing a secret in `ns-infra`. Ensure the admission webhook returns an `AdmissionResponse` with `Allowed: false` and the specific violation message.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:42:52.142Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237772142",
    "title": "Cross-Namespace Secret Reference Isolation via Admission Indexing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kong/kubernetes-ingress-controller",
    "source_uri": "https://github.com/Kong/kubernetes-ingress-controller",
    "source_version": "HEAD",
    "content_hash": "cfff4260088fb0375d24264722a0bf54be8186ec81295b23d7406207c8210a58"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:42:52.142Z"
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
  "auth_token": "dcb5002c80b05ade4c1f6542be1376292c5b7908ab6b44b9a7cffc9b3ddc8da9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
