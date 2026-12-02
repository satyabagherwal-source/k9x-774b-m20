# Candidate Directive: [CD-GYWE] retry etcd availability failures during component startup

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T06:44:59.294Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T06:44:59.294Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T06:44:59.438Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796193899438",
    "title": "retry etcd availability failures during component startup",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "milvus-io-milvus-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1514baaf7abd72dab8bba3395922c62f62fe57c113a14ac99b26510417016fb1"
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
        "Harvested/verified timestamp recorded: 2026-12-02T06:44:59.438Z"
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
  "auth_token": "67b2dc6a6d0e97cd0b740d3d1fa9689f1528579e4ddcc7126bb8459e226ddf34"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
