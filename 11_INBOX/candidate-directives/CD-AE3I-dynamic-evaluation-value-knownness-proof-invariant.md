# Candidate Directive: [CD-AE3I] Dynamic Evaluation Value Knownness Proof Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:02:16.712Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:02:16.712Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:02:16.925Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711336925",
    "title": "Dynamic Evaluation Value Knownness Proof Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "11f8fd1ffbaaa9770130fdeabea58597f9b4bcd27aabe88870da64e12b65632d"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:02:16.925Z"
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
  "auth_token": "d0daaaf0004fc3a85636714c222fc7dc0a4be7b29f7d761af533a6513a789788"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
