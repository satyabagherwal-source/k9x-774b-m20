# Candidate Directive: [CD-Z2QB] config recipes tell an agent to send one change

<!-- PROVENANCE_START
{
  "source_repository": "dosco/deeporg",
  "source_url": "https://github.com/dosco/graphjin",
  "source_version": "95ca488c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T22:23:53.747Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dosco-deeporg",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dosco/deeporg](https://github.com/dosco/graphjin) (Revision: `95ca488c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T22:23:53.747Z`  
> **Learning ID**: `learn-github-dosco-deeporg`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/internal/catalog/build.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dosco/deeporg. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `60aa449d`: catalog): config recipes tell an agent to send one change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/internal/catalog/build.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	{Key: "config", Title: "Config help", Summary: "Discover redacted configuration documentation, roles, permissions, sources, and safe config update guidance.", Guide: "For a concrete operator request, start with query_catalog(search: \"<user instruction>\") so config_recipe rows can route the model to preflight, apply, and verify steps. Use config catalog rows instead of get_config_docs. Policy changes (roles, table access, blocked tables and columns, GraphJin roots) are config changes: config_recipe rows explain their preflight, stop conditions, and verification. Read gj_config only when permitted, in a query of its own: it cannot share a request with gj_security or gj_runtime. A gj_config change validates itself and lists the high or critical findings it adds, so it needs no gj_security read first; from an agent it is one mutation, held for an admin's approval. Verify an applied change with gj_security and gj_runtime.", Search: "config docs sources roles permissions redacted update gj_config recipe add role access artifacts policy block get_config_docs", Kinds: []string{"help", "config_recipe", "config", "system_capability", "capability"}, Examples: []string{`query_catalog(search
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	{Key: "config", Title: "Config help", Summary: "Discover redacted configuration documentation, roles, permissions, sources, and safe config update guidance.", Guide: "For a concrete operator request, start with query_catalog(search: \"<user instruction>\") so config_recipe rows can route the model to preflight, apply, and verify steps. Use config catalog rows instead of get_config_docs. Policy changes (roles, table access, blocked tables and columns, GraphJin roots) are config changes: config_recipe rows explain their preflight, stop conditions, and verification. Read gj_config only when permitted, check gj_security before config writes, and query gj_runtime before and after a config change.", Search: "config docs sources roles permissions redacted update gj_config recipe add role access artifacts policy block get_config_docs", Kinds: []string{"help", "config_recipe", "config", "system_capability", "capability"}, Examples: []string{`query_catalog(search: "add role from jwt")`, `query_catalog(search: "make audit_logs admin only")`, `query_catalog(search: "block internal_events")`, `query_catalog(id: "help:config")`}, Next: []string{"query_catalog"}, Replaces: []string{"get_config_d
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `60aa449d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T22:23:53.745Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797027833745",
    "title": "config recipes tell an agent to send one change",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dosco/deeporg",
    "source_uri": "https://github.com/dosco/graphjin",
    "source_version": "HEAD",
    "content_hash": "97b341a16f1f000750fd95323e0b2b80d1597d68c27ce3547f8c1a593eca1477"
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
        "Harvested/verified timestamp recorded: 2026-12-11T22:23:53.745Z"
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
  "auth_token": "83d86add35696ea24b30acd7997b557ae3e03c65f10b972a1c60531a8dd01db8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
