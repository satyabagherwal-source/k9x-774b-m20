# Candidate Directive: [CD-VRFY] Guarded Iteration Over Unknown Dynamic Values in AST Static Interpreters

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:18:10.072Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:18:10.072Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:18:10.222Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804290222",
    "title": "Guarded Iteration Over Unknown Dynamic Values in AST Static Interpreters",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7f5d41a6abccbe2353339273f7fea90615790eff0e745d3210a90b727798e680"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-09T08:18:10.222Z"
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
  "auth_token": "ea2569b9b549e30c8e7138e9cbba2b6531585013d524c493bbcb1089726faef0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
