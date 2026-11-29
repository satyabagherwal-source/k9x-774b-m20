# Candidate Directive: [CD-NIJ5] the data agent is told why its final was not accepted

<!-- PROVENANCE_START
{
  "source_repository": "dosco/deeporg",
  "source_url": "https://github.com/dosco/graphjin",
  "source_version": "dd775e05",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T22:50:50.897Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dosco-deeporg",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dosco/deeporg](https://github.com/dosco/graphjin) (Revision: `dd775e05`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T22:50:50.897Z`  
> **Learning ID**: `learn-github-dosco-deeporg`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `agent/database_computation_cap_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dosco/deeporg. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `86329eb1`: the data agent is told why its final was not accepted. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `agent/database_computation_cap_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"context"

	ax "github.com/ax-llm/ax/packages/go"
const rankedLotsQuery = `query { green_lots(order_by: { remaining_kg: desc }, limit: 1) { lot_code remaining_kg } }`

func rankedLotsState() *discoveryState {
		"tool": toolExecuteGraphQL, "has_data": true, "error_count": 0, "query": rankedLotsQuery,
	return state
}

// A correct ranking whose column the request names in other words is refused
// once, then let through and recorded, never refused until the step budget
// runs out. Running the same kind of query again earns no second refusal.
func TestAFinalIsRefusedOnceForDatabaseComputation(t *testing.T) {
	state := rankedLotsState()
	if !strings.HasPrefix(state.gateFinalization(), "database_computation_required:") {
		t.Fatal("the first final should be refused")
	state.executions = append(state.executions, state.executions[0])
		t.Fatalf("second final = %q, want it let through", got)
		t.Fatal("the requirement must stay off for the rest of the run")
	}
	evidence := mapValue(state.mergeEvidence(nil))
	if evidence["database_computation_waived"] != true || evidence["database_computation_refusals"] != 1 {
		t.Fatalf("evidence = %v, want one refusal and the let-through recorded", evid
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// A correct ranking whose column the request names in other words is refused
// twice, then let through and recorded — never refused until the step budget
// runs out. A new execution earns a fresh pair of refusals.
func TestDatabaseComputationRefusalsAreCapped(t *testing.T) {
		"tool": toolExecuteGraphQL, "has_data": true, "error_count": 0,
		"query": `query { green_lots(order_by: { remaining_kg: desc }, limit: 1) { lot_code remaining_kg } }`,
	if !strings.HasPrefix(state.gateFinalization(), "database_computation_required:") ||
		!strings.HasPrefix(state.gateFinalization(), "database_computation_required:") {
		t.Fatal("the first two finals should be refused")
		t.Fatalf("third final = %q, want it let through", got)
		t.Fatal("the waiver must hold for the rest of the run")
	if evidence := mapValue(state.mergeEvidence(nil)); evidence["database_computation_waived"] != true {
		t.Fatalf("evidence = %v, want the waiver recorded", evidence)
	fresh := newDiscoveryState("Which green coffee lot has the most kilograms in stock?")
	fresh.executions = append(fresh.executions, state.executions[0])
	fresh.gateFinalization()
	fresh.gateFinalization()
	fresh.executions = append(fresh.executions
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `86329eb1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T22:50:50.895Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795992650895",
    "title": "the data agent is told why its final was not accepted",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dosco/deeporg",
    "source_uri": "https://github.com/dosco/graphjin",
    "source_version": "HEAD",
    "content_hash": "0fab577d85e1a7821013feebc3fd00240da4db93596abc3f86645ecb1239b688"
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
        "Harvested/verified timestamp recorded: 2026-11-29T22:50:50.895Z"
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
  "auth_token": "f021882b46bd2fb41bdb028a1e0bc150c527361f12864c55f84adfacfc3e7ca4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
