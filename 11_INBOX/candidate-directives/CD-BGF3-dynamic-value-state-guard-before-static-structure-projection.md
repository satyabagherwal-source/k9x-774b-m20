# Candidate Directive: [CD-BGF3] Dynamic Value State Guard Before Static Structure Projection

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "ddd7a848",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:24.639Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `ddd7a848`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:24.639Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
		}
	}
	return false
}
```

**VERIFICATION METHOD**:
Enforce AST guard compliance via unit tests using synthetic unknown `cty.UnknownVal(cty.String)` elements wrapped in complex maps, asserting zero panics and verifying clean fallback behavior:
```go
func TestSafelyExtractValueMap_UnknownElement(t *testing.T) {
	unknownLocal := cty.ObjectVal(map[string]cty.Value{
		"unresolved_ref": cty.UnknownVal(cty.String),
	})
	assert.NotPanics(t, func() {
		_, ok := SafelyExtractValueMap(unknownLocal)
		assert.False(t, ok, "Expected incomplete dynamic evaluation to defer safely")
	})
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:24.637Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582684637",
    "title": "Dynamic Value State Guard Before Static Structure Projection",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "b3d788b4f7e0415d5bb63404c438ee58a5b1aa8b960ac726b98abacc973b25ed"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:24.637Z"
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
  "auth_token": "74955d094c6d0c37362dfd94e6696849da7ea477bebc00970dec3d43f85c59a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
