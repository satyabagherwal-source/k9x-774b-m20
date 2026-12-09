# Candidate Directive: [CD-DBCT] where provider marks are tracked for resource instances

<!-- PROVENANCE_START
{
  "source_repository": "opentofu-opentofu-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T16:27:42.472Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-opentofu-opentofu-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu-opentofu-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T16:27:42.472Z`  
> **Learning ID**: `LEARN-EVO-opentofu-opentofu-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/lang/eval/internal/configgraph/resource_instance.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in opentofu/opentofu. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6a27262f`: where provider marks are tracked for resource instances. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/lang/eval/internal/configgraph/resource_instance.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		// We must pass the marks from the provider instance selection into the
		// configVal because the values that were returned may vary depending on
		// the provider configuration.
		_, providerInstMarks := providerInst.Unmark()
		RemoveNonDependencyMarks(providerInstMarks)
		configVal = configVal.WithMarks(providerInstMarks)

	configVal := diagsHandledElsewhere(ri.ConfigValue(ctx))

	providerInst, _ := ri.ProviderInstance(ctx)
	_, providerInstMarks := providerInst.Unmark()
	RemoveNonDependencyMarks(providerInstMarks)
	configVal = configVal.WithMarks(providerInstMarks)

	preconditionMarks := MarksFromAllRules(ctx, ri.Preconditions(ctx, cty.DynamicVal.WithSameMarks(configVal)))
	configVal = configVal.WithMarks(preconditionMarks)
	postconditionMarks := MarksFromAllRules(ctx, ri.Postconditions(ctx, cty.DynamicVal.WithSameMarks(configVal)))
	configVal = configVal.WithMarks(postconditionMarks)
		for depInst := range ContributingResourceInstances(configVal) {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		// We must pass the marks from the provider instance selection into the
		// result because the values that were returned may vary depending on
		// the provider configuration.
		_, providerInstMarks := providerInst.Unmark()
		RemoveNonDependencyMarks(providerInstMarks)
		resultVal = resultVal.WithMarks(providerInstMarks)

	// FIXME: This should also take into account:
	// - indirect references through the configuration of the provider instance
	//   this resource instance uses (which should arrive as marks on the
	//   [ProviderInstanceRefType] value that represents the provider instance),
	//   once we've actually got a Valuer to return the provider instance

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T16:27:42.649Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796833662648",
    "title": "where provider marks are tracked for resource instances",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "opentofu-opentofu-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "78d6f7f223735bdd2bb567b2a2648a5ff8626055ac047da459ba4adef8e0d23a"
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
        "Harvested/verified timestamp recorded: 2026-12-09T16:27:42.649Z"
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
  "auth_token": "2d65cf96301e4ef8956ae7a266b2a6e8d4afde222b34bbad6704a7a4c2e581c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
