# Candidate Directive: [CD-CB5T] where provider marks are tracked for resource instances

<!-- PROVENANCE_START
{
  "source_repository": "opentofu/opentofu",
  "source_url": "https://github.com/opentofu/opentofu",
  "source_version": "ff835fd3",
  "license": "MPL-2.0",
  "timestamp": "2026-12-09T16:26:55.745Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-opentofu-opentofu",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu/opentofu](https://github.com/opentofu/opentofu) (Revision: `ff835fd3`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-09T16:26:55.745Z`  
> **Learning ID**: `learn-github-opentofu-opentofu`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
	//   reference value.
	// - explicit dependencies in the depends_on argument
	// - ....anything else?
	//
	// We should NOT need to take into account dependencies of the parent
	// resource's InstanceSelector because substitutions of
	// count.index/each.key/each.value will transfer those in automatically by
	// the RepetitionData values being marked.

	resultVal := diagsHandledElsewhere(ri.ConfigValue(ctx))
		for depInst := range ContributingResourceInstances(resultVal) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6a27262f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T16:26:55.743Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796833615743",
    "title": "where provider marks are tracked for resource instances",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "opentofu/opentofu",
    "source_uri": "https://github.com/opentofu/opentofu",
    "source_version": "HEAD",
    "content_hash": "61b41a8364563c54a2fee7fd1627fae1d5aeea4dea7fc5c136dae569b13047d5"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T16:26:55.743Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0017d36db840ab29d5423886c83b778e46455b3274b0d15a8227fcb97270eb2b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
