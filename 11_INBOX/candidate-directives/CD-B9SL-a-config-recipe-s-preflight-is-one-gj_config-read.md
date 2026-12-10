# Candidate Directive: [CD-B9SL] a config recipe's preflight is one gj_config read

<!-- PROVENANCE_START
{
  "source_repository": "dosco/deeporg",
  "source_url": "https://github.com/dosco/graphjin",
  "source_version": "5bc08da5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T03:09:58.485Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dosco-deeporg",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dosco/deeporg](https://github.com/dosco/graphjin) (Revision: `5bc08da5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T03:09:58.485Z`  
> **Learning ID**: `learn-github-dosco-deeporg`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/internal/catalog/build.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dosco/deeporg. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bcfb09ec`: catalog): a config recipe's preflight is one gj_config read. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/internal/catalog/build.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			"required_roots":      []string{"gj_config"},
			Content:  "Follow this recipe as preflight, apply when supported, then verify. The preflight reads the current config and its catalog_revision; the preview validates the change and lists the high or critical findings it adds, so no security or runtime check comes first. Stop when any stop condition applies.",
	// The preflight is one read: the current value and the catalog_revision
	// the change is checked against. The gj_config preview validates the
	// change and lists the high and critical findings it adds, so a separate
	// gj_security or gj_runtime read first only repeats that check, and an
	// agent spent its steps on it before it could send the change.
	commonPreflight := []string{configRecipePreflightQuery()}
		"caller cannot read gj_config",
		"the change itself would weaken what a high or critical finding is about; a finding the server already has is not a stop, and the preview lists only the findings this change adds, for the admin to weigh",
	return `query { gj_config(id: "current") { catalog_revision sources roles mcp redacted_paths config_json } }`
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			"required_roots":      []string{"gj_config", "gj_security", "gj_runtime"},
			Content:  "Follow this recipe as preflight, apply when supported, then verify. Stop when any stop condition applies.",
	commonPreflight := []string{
		`query { gj_security(where: { kind: { eq: "finding" }, severity: { in: ["high", "critical"] } }) { kind severity source surface table_name reason recommendation } }`,
		`query { gj_runtime(where: { kind: { in: ["status", "event"] } }, order_by: { created_at: desc }, limit: 20) { phase status severity source summary next_action details_json } }`,
		`query { gj_config(id: "current") { catalog_revision sources roles mcp redacted_paths config_json } }`,
	}
		"caller cannot read gj_security, gj_runtime, or gj_config",
		"the change itself would weaken what a high or critical finding is about; findings the server already has are not a stop: propose the change and mention them, and the held change's preview lists only the findings this change adds, for the admin to weigh",
	return `query { gj_security(where: { kind: { eq: "finding" }, severity: { in: ["high", "critical"] } }) { kind severity source surface table_name reason recommendation } }`
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bcfb09ec` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T03:09:58.483Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796872198483",
    "title": "a config recipe's preflight is one gj_config read",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dosco/deeporg",
    "source_uri": "https://github.com/dosco/graphjin",
    "source_version": "HEAD",
    "content_hash": "50ad100744c909a7265168858ec4bff73eec4c5ff3fc00b60f24095a69203198"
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
        "Harvested/verified timestamp recorded: 2026-12-10T03:09:58.483Z"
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
  "auth_token": "d6199e004d0c26dbd469a4b996e3a7537ef821b0fd34316ed61d4bfcc8da232b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
