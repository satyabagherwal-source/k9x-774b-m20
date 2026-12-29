# Candidate Directive: [CD-QZ1V] Symmetric Conflict Diffing for Cross-Resource Reconciliation Fan-Out

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/gatekeeper",
  "source_url": "https://github.com/open-policy-agent/gatekeeper",
  "source_version": "47daa20d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T06:27:53.203Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-gatekeeper",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/gatekeeper](https://github.com/open-policy-agent/gatekeeper) (Revision: `47daa20d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T06:27:53.203Z`  
> **Learning ID**: `learn-github-open-policy-agent-gatekeeper`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an object's registration can introduce or resolve conflicts with peer objects, the reconciler MUST compute the symmetric difference between previous conflict dependencies and new conflict dependencies ($\Delta = (P \setminus N) \cup (N \setminus P)$). It MUST enqueue reconciliation events for all peers in $\Delta$, excluding its own identity.

**WHY**:
Updating only the current object leaves peer resources in stale error or active states. For instance, if Mutator A conflicts with Mutator B, deleting or modifying Mutator A resolves the conflict for Mutator B. If Mutator B is not re-enqueued, its status will permanently report a conflict error until the pod restarts or Mutator B is touched.

**WHEN TO APPLY**:
Apply to admission mutation graphs, route table updates, resource allocation systems, dependency injection containers, and declarative policy engines where multiple resources compete for identical target paths.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package reconciler

type ID struct {
	Group     string
	Kind      string
	Namespace string
	Name      string
}

type IDSet map[ID]struct{}

func SymmetricDifference(a, b IDSet) IDSet {
	diff := make(IDSet)
	for id := range a {
		if _, exists := b[id]; !exists {
			diff[id] = struct{}{}
		}
	}
	for id := range b {
		if _, exists := a[id]; !exists {
			diff[id] = struct{}{}
		}
	}
	return diff
}

func (r *Reconciler) ReconcileConflictLifecycle(ctx context.Context, id ID) error {
	previousConflicts := r.system.GetConflicts(id)
	
	// Apply updates or deletions to in-memory graph
	if err := r.syncSystem(id); err != nil {
		return err
	}
	
	newConflicts := r.system.GetConflicts(id)
	
	// Compute resources whose conflict status flipped (became conflicted or un-conflicted)
	affectedPeers := SymmetricDifference(previousConflicts, newConflicts)
	delete(affectedPeers, id) // Self is already processed in current reconcile loop
	
	// Queue updates for all affected peers via generic controller event channel
	for peerID := range affectedPeers {
		r.peerQueue.Enqueue(peerID)
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Only notifying current conflicts or clearing self state
func (r *Reconciler) BadReconcile(id ID) {
	_ = r.system.Upsert(id)
	conflicts := r.system.GetConflicts(id)
	// INCORRECT: Completely ignores mutators that were previously broken by this object
	// but are now unblocked, leaving them stuck in MutatorStatusError.
	for c := range conflicts {
		r.peerQueue.Enqueue(c)
	}
}
```

**VERIFICATION METHOD**:
Run property-based concurrency tests verifying graph convergence:
```go
func TestSymmetricConflictConvergence(t *testing.T) {
	rec := setupReconciler()
	idA := ID{Name: "mutator-a"}
	idB := ID{Name: "mutator-b"} // conflicting with A on field spec.containers[0].image
	
	rec.Upsert(idA)
	rec.Upsert(idB)
	require.True(t, rec.HasConflict(idA))
	require.True(t, rec.HasConflict(idB))
	
	// Delete Mutator A
	rec.Delete(idA)
	
	// Check that Mutator B is triggered and reaches active state without manual intervention
	assert.Eventually(t, func() bool {
		return !rec.HasConflict(idB) && rec.GetStatus(idB).Active
	}, 2*time.Second, 50*time.Millisecond)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T06:27:53.202Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798525673202",
    "title": "Symmetric Conflict Diffing for Cross-Resource Reconciliation Fan-Out",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/gatekeeper",
    "source_uri": "https://github.com/open-policy-agent/gatekeeper",
    "source_version": "HEAD",
    "content_hash": "a9b68ab2c5403a87010f75d0d4227b2f3231c55d79de1736594887e1eb1fd873"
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
        "Harvested/verified timestamp recorded: 2026-12-29T06:27:53.202Z"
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
  "auth_token": "1fa3f243419891479788cd87499c01482ba08db0c8868d42986d6d54aabdff35"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
