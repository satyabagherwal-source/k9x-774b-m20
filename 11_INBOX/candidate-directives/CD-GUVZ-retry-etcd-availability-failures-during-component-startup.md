# Candidate Directive: [CD-GUVZ] retry etcd availability failures during component startup

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "fa4b3a57",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T06:44:54.239Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `fa4b3a57`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T06:44:54.239Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cmd/roles/roles.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8193ba35`: retry etcd availability failures during component startup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/roles/roles.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
func runComponent[T component](ctx context.Context, shutdown <-chan struct{},
	// A creator may still be waiting for etcd. Let the readiness wait cancel
	// incomplete startup even if the synchronous preparation has not returned.
	select {
	case <-sign:
	case <-shutdown:
	}
	return runComponent(ctx, mr.closed, localMsg, components.NewProxy, metrics.RegisterProxy)
	return runComponent(ctx, mr.closed, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
	return runComponent(ctx, mr.closed, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewDataNode, metrics.RegisterDataNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewCDC, metrics.RegisterCDC)
			if len(futures) > 0 && lo.EveryBy(futures, (*conc.Future[component]).Done) {
				// All roles finished before we observed shutdown. Collect their
				// results with the component context intact for ordered Stop.
				selectCases[0].Chan = reflect.Value{}
				continue
			}
		role := roles[index-1]
		component, err := futures[index-1].Await()
	
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
func runComponent[T component](ctx context.Context,
	<-sign
	return runComponent(ctx, localMsg, components.NewProxy, metrics.RegisterProxy)
	return runComponent(ctx, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
	return runComponent(ctx, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
	return runComponent(ctx, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
	return runComponent(ctx, localMsg, components.NewDataNode, metrics.RegisterDataNode)
	return runComponent(ctx, localMsg, components.NewCDC, metrics.RegisterCDC)
	readyCount := 0
		} else {
			role := roles[index-1]
			component, err := futures[index-1].Await()
			readyCount++
			if err != nil {
				mlog.Warn(context.TODO(), "component is not ready before closing", mlog.String("role", role), mlog.Err(err))
				cancel()
				return nil, err
			} else {
				componentMap[role] = &stopOnceComponent{component: component}
				mlog.Info(context.TODO(), "component is ready", mlog.String("role", role))
			}
		selectCases[index] = reflect.SelectCase{
			Dir:  reflect.SelectRecv,
			Chan: reflect.ValueOf(nil),
		if readyCount == len(componentFutureMap) {
			break
	return componentMap, nil
fu
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8193ba35` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T06:44:54.237Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796193894237",
    "title": "retry etcd availability failures during component startup",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "milvus-io/milvus",
    "source_uri": "https://github.com/milvus-io/milvus",
    "source_version": "HEAD",
    "content_hash": "952fe126ad49a5a8372b5e81e5d21c7f2d1e55e11e51edf9f11e1d4bbbb230ea"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T06:44:54.237Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "8c66f65bceaa638a8fbb7d42d56c12fbea725969869ca4a5e194993149cfd767"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
