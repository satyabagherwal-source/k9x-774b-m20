# Candidate Directive: [CD-CWFY] Dynamic Value State Guard Before Static Structure Projection

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:32:31.856Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:32:31.856Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When transforming dynamic abstract-syntax-tree (AST) evaluation representations (such as HashiCorp `cty.Value`, dynamic JSON nodes, or language interpreter symbols) into concrete native Go maps or slices, the system MUST assert completeness (`IsKnown()` and `!IsNull()`) at every level of nesting BEFORE executing structural accessors (`AsValueMap()`, `ElementIterator()`, or typed slice conversions). If an unknown or null value is detected, the evaluator MUST defer expansion or branch gracefully to a deferred-evaluation state.

**WHY**:
Dynamic AST libraries (e.g., `github.com/zclconf/go-cty/cty`) explicitly define accessor panics by contract (`panic: can't use ElementIterator on unknown value`). In systems performing static analysis of declarative configurations (Terraform, CloudFormation, Helm), configurations frequently contain uncomputed outputs from downstream modules or unsupplied variables. Calling structure reflection methods without a known-state guard panics the runtime thread, crashing the static analysis pass.

**WHEN TO APPLY**:
Applies to any configuration parser, Terraform evaluator, JSON/YAML deserializer, or AST interpreter handling partial, deferred, or uncalculated runtime states.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Safe recursive validation of cty.Value before projection to map/slice
func SafelyExtractValueMap(val cty.Value) (map[string]cty.Value, bool) {
	// Guard against uncomputed runtime symbols or null AST leaves
	if !val.IsKnown() || val.IsNull() {
		return nil, false
	}

	valType := val.Type()
	if !valType.IsObjectType() && !valType.IsMapType() {
		return nil, false
	}

	// Iterate safely across elements without risking ElementIterator panics
	result := make(map[string]cty.Value)
	for it := val.ElementIterator(); it.Next(); {
		k, v := it.Element()
		if !k.IsKnown() || k.IsNull() {
			return nil, false
		}
		// If nested value is unknown, mark whole structure as requiring deferred expansion
		if !v.IsKnown() {
			return nil, false
		}
		result[k.AsString()] = v
	}
	return result, true
}
```

**NEGATIVE CONSTRAINT**:
```go
// DANGEROUS ANTI-PATTERN: Blindly assuming parsed locals or attributes are known
func localHasDynamicValues(val cty.Value) bool {
	// PANIC HAZARD: If val represents an uncomputed module output (e.g. module.queue.arn),
	// AsValueMap() immediately panics with "can't use ElementIterator on unknown value"
	for _, nestedVal := range val.AsValueMap() {
		if !nestedVal.IsKnown() {
			return true

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:32:32.059Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582752059",
    "title": "Dynamic Value State Guard Before Static Structure Projection",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c78a38888240d470a5a35a34807260ceeeea0008603f9916f9988917c184867e"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:32:32.060Z"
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
  "auth_token": "06a5e53178a51163c0e31de325ebb52f09782fd3b6e7b4a7496e4e21eaa3e389"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
