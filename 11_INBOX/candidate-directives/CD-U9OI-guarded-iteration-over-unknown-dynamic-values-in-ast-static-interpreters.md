# Candidate Directive: [CD-U9OI] Guarded Iteration Over Unknown Dynamic Values in AST Static Interpreters

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "131ecc42",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:17:00.546Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `131ecc42`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:17:00.546Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before calling structural reflection, map iteration, or element iteration methods (`AsValueMap()`, `ElementIterator()`, `LengthInt()`) on dynamically evaluated AST nodes (such as `cty.Value` or generic JSON objects), the evaluator MUST assert `IsKnown()` and `!IsNull()`. If the value represents an unresolved future output, evaluation of dependent blocks MUST be deferred or returned as unknown rather than evaluated eagerly.

**WHY**:
In declarative configuration languages (Terraform, CloudFormation), values derived from remote modules, dynamic state, or environment variables are unresolved during static offline parsing. Iteration on unknown values throws runtime panics (`panic: can't use ElementIterator on unknown value`), crashing the scanner process.

**WHEN TO APPLY**:
Static analysis AST interpreters, HCL/JSON/YAML symbolic evaluators, meta-arguments expansion (`for_each`, `count`), and graph traversal algorithms.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package parser

import (
	"github.com/zclconf/go-cty/cty"
)

// SafeCheckDynamicValues recursively checks if a value contains unknown leaf nodes
func SafeCheckDynamicValues(val cty.Value) bool {
	// Guard against unconstructed, null, or dynamic/unknown tokens
	if !val.IsKnown() || val.IsNull() {
		return true
	}

	valType := val.Type()
	if valType.IsPrimitiveType() {
		return false
	}

	if valType.IsMapType() || valType.IsObjectType() {
		// INVARIANT: Never call AsValueMap() before asserting val.IsKnown()
		for _, element := range val.AsValueMap() {
			if SafeCheckDynamicValues(element) {
				return true
			}
		}
		return false
	}

	if valType.IsListType() || valType.IsSetType() || valType.IsTupleType() {
		it := val.ElementIterator()
		for it.Next() {
			_, element := it.Element()
			if SafeCheckDynamicValues(element) {
				return true
			}
		}
		return false
	}

	return false
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blind map extraction assuming all parsed AST nodes are fully materialized
func LocalHasDynamicValues(val cty.Value) bool {
	// PANIC HAZARD: If val represents an unresolved module output (cty.UnknownVal),
	// AsValueMap() triggers an immediate unhandled panic in go-cty.
	for _, v := range val.AsValueMap() { 
		if !v.IsKnown() {
			return true
		}
	}
	return false
}
```

**VERIFICATION METHOD**:
Fuzz dynamic expressions with `cty.UnknownVal(cty.DynamicVal)`:
```go
func TestSafeCheckDynamicValues_Unknown(t *testing.T) {
	unknownMap := cty.UnknownVal(cty.Map(cty.String))
	assert.NotPanics(t, func() {
		isDynamic := SafeCheckDynamicValues(unknownMap)
		assert.True(t, isDynamic)
	})
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:00.545Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804220545",
    "title": "Guarded Iteration Over Unknown Dynamic Values in AST Static Interpreters",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "3a96190e4d03025b72253feb320ca3f79170a2288cf9d95b354541ed4d880873"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:00.545Z"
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
  "auth_token": "ccd6288a6021a574ce9e56f19c0ca73c0fd5263e4142e7bf6f9a25c3a621f7c4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
