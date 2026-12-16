# Candidate Directive: [CD-WAZ3] Monotonic Key-Set and ResourceVersion Coupled Validation in Kubernetes Status Polling

<!-- PROVENANCE_START
{
  "source_repository": "rook/rook",
  "source_url": "https://github.com/rook/rook",
  "source_version": "ec3bb6e5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:16:17.295Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rook-rook",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rook/rook](https://github.com/rook/rook) (Revision: `ec3bb6e5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:16:17.295Z`  
> **Learning ID**: `learn-github-rook-rook`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: 
When writing client integration test harnesses or polling loops that wait for controller status updates on mutating Kubernetes resources, the wait invariant **MUST NOT** rely solely on collection length equality (e.g., `len(status.items) == expectedCount`). The validation predicate **MUST** verify that the resource's `metadata.resourceVersion` (or `status.observedGeneration`) has strictly incremented beyond the baseline recorded prior to applying the mutation.

**WHY**: 
In-place mutations of existing Kubernetes resources (e.g., modifying keys in a Secret, updating CephObjectStoreUser quotas) do not change the number of elements in downstream `.status.keys` arrays. A naive polling condition that checks `len(status.keys) == N` passes immediately against stale cached status from the previous reconciliation loop. The test then executes subsequent assertions (such as comparing expected `resourceVersion` values) against the un-reconciled live object, producing intermittent race condition failures in CI/CD pipelines.

**WHEN TO APPLY**: 
Integration harnesses, end-to-end testing suites, and operator client watchers observing objects updated via optimistic concurrency control (`resourceVersion`).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// CORRECT: Invariant couples generation/resourceVersion tracking with collection state
func WaitForStatusSecretUpdate(
    ctx context.Context, 
    client crclient.Client, 
    user *cephv1.CephObjectStoreUser, 
    baseResourceVersion string, 
    expectedCount int, 
    timeout time.Duration,
) error {
    return wait.PollUntilContextTimeout(ctx, 200*time.Millisecond, timeout, true, func(ctx context.Context) (bool, error) {
        liveUser := &cephv1.CephObjectStoreUser{}
        err := client.Get(ctx, types.NamespacedName{Name: user.Name, Namespace: user.Namespace}, liveUser)
        if err != nil {
            return false, err
        }

        // GUARD 1: Prevent evaluation against stale status by enforcing monotonic ResourceVersion transition
        if liveUser.ResourceVersion == baseResourceVersion {
            return false, nil // Reconciler has not committed changes yet
        }

        // GUARD 2: Check semantic state length
        if len(liveUser.Status.Keys) != expectedCount {
            return false, nil
        }

        // GUARD 3: Validate individual references reflect post-mutation generation
        for _, ref := range liveUser.Status.Keys {
            if ref.ResourceVersion == "" || ref.ResourceVersion == baseResourceVersion {
                return false, nil
            }
        }

        return true, nil
    })
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Waiting only for element count when mutating existing items
func BadWaitForStatusKeys(t *testing.T, liveUser *cephv1.CephObjectStoreUser, expected int) {
    // Fails intermittently: if liveUser already had 'expected' keys from creation,
    // this wait immediately returns true before operator reconciles new secret data!
    err := wait.PollImmediate(100*time.Millisecond, 10*time.Second, func() (bool, error) {
        return len(liveUser.Status.Keys) == expected, nil
    })
    require.NoError(t, err)
    // Downstream assert immediately fails with stale ResourceVersion mismatch
    assert.Equal(t, liveUser.Status.Keys[0].ResourceVersion, newExpectedResourceVersion)
}
```

**VERIFICATION METHOD**:
Execute continuous stress loops against in-place mutating integration tests:
```bash
go test -race -run TestObjectStoreUserKeys -count 50 ./tests/integration/object/...
```
Assert zero failures related to stale resource versions or mismatching secret payloads.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:17.295Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408977295",
    "title": "Monotonic Key-Set and ResourceVersion Coupled Validation in Kubernetes Status Polling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rook/rook",
    "source_uri": "https://github.com/rook/rook",
    "source_version": "HEAD",
    "content_hash": "47e3e72c87b4599e32a959849853b03b499870039a3b5f89075713c09d07f342"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:17.295Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c5803852a7c9ed2769a7da737371fe5a9351557619aa615c5d1e3c89c826465c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
