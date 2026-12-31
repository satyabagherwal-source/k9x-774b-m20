# Candidate Directive: [CD-8IJV] Dynamic Evaluation Value Knownness Proof Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "acbef9ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T10:00:49.387Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `acbef9ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T10:00:49.387Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Before invoking collection reflection or traversal operators (such as `cty.Value.AsValueMap()`, `ElementIterator()`, or slice indices) on dynamic expressions within configuration evaluators, the runtime MUST assert that the value is known (`val.IsKnown()`) and marked (`!val.IsNull()`). Unresolved dynamic values MUST be caught and treated as deferred or unknown expressions rather than invoking methods that panic on unknown types.

**WHY**:
In declarative infrastructure languages like Terraform, values derived from unresolved module outputs, remote state, or runtime provider outputs are typed as unknown during static evaluation. Calling `AsValueMap()` or iterating over an unknown `cty.Value` panics immediately with `"can't use ElementIterator on unknown value"`, crashing the entire scanner binary before security results can be generated.

**WHEN TO APPLY**:
Static evaluation engines, expression evaluators, HCL2 analyzers, and AST walk algorithms operating on partial or pre-apply infrastructure graphs.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
func (e *evaluator) localHasDynamicValues(val cty.Value) bool {
	// Guard 1: Assert knownness before structural examination
	if !val.IsKnown() {
		return true
	}
	// Guard 2: Assert presence
	if val.IsNull() {
		return false
	}

	// Guard 3: Safe traversal conditioned on type-specific knownness
	ty := val.Type()
	if ty.IsMapType() || ty.IsObjectType() {
		for it := val.ElementIterator(); it.Next(); {
			_, elementVal := it.Element()
			if !elementVal.IsKnown() || e.localHasDynamicValues(elementVal) {
				return true
			}
		}
	}
	return false
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Calling collection methods directly on unresolved cty values
func (e *evaluator) localHasDynamicValues(val cty.Value) bool {
	// Unsafe: If val represents an uncomputed module output, AsValueMap panics!
	valMap := val.AsValueMap() 
	for _, v := range valMap {
		if !v.IsKnown() { return true }
	}
	return false
}
```

**VERIFICATION METHOD**:
Property test passing intentionally uncalculated/unknown `cty.UnknownVal(cty.DynamicVal)` values through evaluation routines to guarantee panic-free handling:
```go
func Test_UnknownValueEvaluationSafety(t *testing.T) {
	unknownMap := cty.MapVal(map[string]cty.Value{
		"nested": cty.UnknownVal(cty.Object(map[string]cty.Type{"id": cty.String})),
	})
	assert.NotPanics(t, func() {
		_ = evaluator.LocalHasDynamicValues(unknownMap)
	})
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:00:49.387Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711249387",
    "title": "Dynamic Evaluation Value Knownness Proof Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "0cb044b7ce278a893eb6c42806f52c6b4caa371fdaf8a22e50cee53a7cac92f8"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:00:49.387Z"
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
  "auth_token": "0bc3252f85f8179e7480df2943bdaeac454e2843e2d04d3fedf549be78860b52"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
