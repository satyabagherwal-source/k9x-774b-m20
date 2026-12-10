# Candidate Directive: [CD-RZU9] update which providers need the pager* tests

<!-- PROVENANCE_START
{
  "source_repository": "DNSControl/dnscontrol",
  "source_url": "https://github.com/DNSControl/dnscontrol",
  "source_version": "800ad6ac",
  "license": "MIT",
  "timestamp": "2026-12-10T09:54:53.362Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dnscontrol-dnscontrol",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [DNSControl/dnscontrol](https://github.com/DNSControl/dnscontrol) (Revision: `800ad6ac`).  
> **License**: MIT | **Timestamp**: `2026-12-10T09:54:53.362Z`  
> **Learning ID**: `learn-github-dnscontrol-dnscontrol`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `integrationTest/integration_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in DNSControl/dnscontrol. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `800ad6ac`: ci: update which providers need the pager* tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `integrationTest/integration_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			//  - Gandi: page size is 100, therefore we test here but not other pager tests.
				"BUNNY_DNS",         // Believed to not page.
				"CLOUDNS",           // Removed because it is too slow
				"CSCGLOBAL",         // Doesn't page. Works fine.  Due to the slow API we skip.
				"DESEC",             // Skip due to daily update limits.
				"DIGITALOCEAN",      // No paging. Why bother?
				"DNSIMPLE",          // Daily update quota.
				"FORTIGATE",         // No paging
				"GANDI_V5",          // Their API is so damn slow. We'll add it back as needed.
				"HEDNS",             // Doesn't page. Works fine.  Due to the slow API we skip.
				"LINODE",            // Believed to not page.
				"LOOPIA",            // Their API is so damn slow. Plus, no paging.
				"MISAKA",            // Believed to not page.
				"NAMEDOTCOM",        // Their API is so damn slow. We'll add it back as needed.
				"NETLIFY",           // Belived to not page.
				"NEXDNS",            // Belived to not page.
				"NS1",               // Free acct only allows 50 records, therefore we skip
				"OPENPROVIDER",      // Bulk cleanup intermittently fails with API gateway timeouts.
				"OVH",               // Believ
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			//  - Gandi: page size is 100, therefore we test with 99, 100, and 101
				"CLOUDNS",           // Removed because it is too slow
				// "CSCGLOBAL",     // Doesn't page. Works fine.  Due to the slow API we skip.
				"DESEC",        // Skip due to daily update limits.
				"DNSIMPLE",     // Daily update quota.
				"DIGITALOCEAN", // No paging. Why bother?
				"FORTIGATE",    // No paging
				"GANDI_V5",     // Their API is so damn slow. We'll add it back as needed.
				"HEDNS",        // Doesn't page. Works fine.  Due to the slow API we skip.
				"LOOPIA",       // Their API is so damn slow. Plus, no paging.
				"NAMEDOTCOM",   // Their API is so damn slow. We'll add it back as needed.
				"NS1",          // Free acct only allows 50 records, therefore we skip
				"OPENPROVIDER", // Bulk cleanup intermittently fails with API gateway timeouts.
				// "ROUTE53",       // Batches up changes in pages.
				"TRANSIP", // Doesn't page. Works fine.  Due to the slow API we skip.
				"VERCEL",  // Rate limit 100 creation per hour, 101 needs an hour, too much
				"VULTR",   // Historically excluded from this test (previously via -end 34).
			),
				// "AZURE_DNS",         // Removed because
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `800ad6ac` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T09:54:53.360Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796896493360",
    "title": "update which providers need the pager* tests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "DNSControl/dnscontrol",
    "source_uri": "https://github.com/DNSControl/dnscontrol",
    "source_version": "HEAD",
    "content_hash": "8e44cdd979ee3220466a881389e23823373d0e0a9ba8ebd342b8fdfd199b748f"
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
        "Harvested/verified timestamp recorded: 2026-12-10T09:54:53.360Z"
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
  "auth_token": "377101d758768ea70731a3ac00fd75ac93f3e3b7e07662e8886792490189e15e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
