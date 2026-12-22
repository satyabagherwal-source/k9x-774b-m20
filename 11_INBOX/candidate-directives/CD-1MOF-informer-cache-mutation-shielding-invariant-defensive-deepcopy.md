# Candidate Directive: [CD-1MOF] Informer Cache Mutation Shielding Invariant (Defensive DeepCopy)

<!-- PROVENANCE_START
{
  "source_repository": "nginx/kubernetes-ingress",
  "source_url": "https://github.com/nginx/kubernetes-ingress",
  "source_version": "f1832325",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:30:27.087Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nginx-kubernetes-ingress",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nginx/kubernetes-ingress](https://github.com/nginx/kubernetes-ingress) (Revision: `f1832325`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:30:27.087Z`  
> **Learning ID**: `learn-github-nginx-kubernetes-ingress`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any application accessing resources retrieved from Kubernetes `cache.Store` or `cache.Indexer` **MUST NOT** return direct pointer references to caller components if callers will modify or store references to those structs. The store or lister **MUST** execute `.DeepCopy()` before returning references across subsystem boundaries.

**WHY**:
In client-go, cache stores retain in-memory pointers to deserialized API objects. If an ingress controller or sync worker inspects an object and mutates fields (such as updating `.Status.LoadBalancer.Ingress`, normalising annotations, or trimming string maps) directly on the retrieved pointer, it directly corrupts the informer's underlying in-memory cache without an API round-trip. This results in data races across concurrent reader goroutines, silent drift between the Kubernetes API server and the local controller state, and bypassed event notifications (because informers compare incoming updates against this mutated memory).

**WHEN TO APPLY**:
Apply across all custom Kubernetes controllers, operators, admission webhooks, and client-go consumers reading objects via Informers or `cache.Store`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package listers

import (
	networking "k8s.io/api/networking/v1"
	"k8s.io/client-go/tools/cache"
)

type StoreToIngressLister struct {
	cache.Store
}

// GetByKeySafe returns an isolated, fully deep-copied Ingress instance
// ensuring zero memory mutation leakage into the shared cache.Store.
func (s *StoreToIngressLister) GetByKeySafe(key string) (*networking.Ingress, bool, error) {
	item, exists, err := s.Store.GetByKey(key)
	if !exists || err != nil {
		return nil, exists, err
	}
	// Invariant: Always invoke DeepCopy() prior to releasing the pointer to callers
	copiedIngress := item.(*networking.Ingress).DeepCopy()
	return copiedIngress, true, nil
}

// List returns a slice containing deep copies of every cached object
func (s *StoreToIngressLister) List() (ingList networking.IngressList, err error) {
	rawItems := s.Store.List()
	ingList.Items = make([]networking.Ingress, len(rawItems))
	for i, item := range rawItems {
		// DeepCopy preserves the immutability of underlying cache elements
		ingList.Items[i] = *item.(*networking.Ingress).DeepCopy()
	}
	return ingList, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER leak raw cache pointers to mutating routines
func (s *UnsafeLister) GetUnsafe(key string) (*networking.Ingress, bool, error) {
	item, exists, err := s.Store.GetByKey(key)
	if !exists || err != nil {
		return nil, false, err
	}
	// VIOLATION: Caller can mutate this pointer!
	// Subsequent operations on s.Store reflect the mutation without API persistence.
	return item.(*networking.Ingress), true, nil
}
```

**VERIFICATION METHOD**:
Implement a unit test utilizing `reflect.DeepEqual`: Retrieve an object via `GetByKeySafe`, modify an annotation or label in memory, re-fetch the object from the store, and assert via `assert.NotEqual(t, fetchedAgain, mutatedObject)` and `assert.Equal(t, fetchedAgain, originalObject)`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:30:27.086Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797928227086",
    "title": "Informer Cache Mutation Shielding Invariant (Defensive DeepCopy)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nginx/kubernetes-ingress",
    "source_uri": "https://github.com/nginx/kubernetes-ingress",
    "source_version": "HEAD",
    "content_hash": "de8d404b06a8f6620014cd561b2794ebc339daa85824fc5c7ba04e6bad6a4aaf"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:30:27.086Z"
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
  "auth_token": "60ebe7e401eac43e0b626b7516f1811d00143d2ed0267177ca90182b43eab374"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
