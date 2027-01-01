# Candidate Directive: [CD-NUM0] Upstream Module Divergence Containment via Go `replace` Directive

<!-- PROVENANCE_START
{
  "source_repository": "vcaesar/riot",
  "source_url": "https://github.com/vcaesar/riot",
  "source_version": "06dc7790",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:26.040Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vcaesar-riot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vcaesar/riot](https://github.com/vcaesar/riot) (Revision: `06dc7790`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:26.040Z`  
> **Learning ID**: `learn-github-vcaesar-riot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an upstream transitive dependency becomes abandoned, breaks ABI stability, or contains critical performance bugs that require localized patching, the repository MUST declare a concrete module fork via a Go `replace` directive in `go.mod` pointing to an organization-controlled, audited fork with an explicit tag, and MUST NOT maintain vendored ad-hoc source patches inside local directories without module metadata.

**WHY**:
Search engines rely heavily on underlying FST engines (e.g., `vellum`) and compression formats. Unpinned or dirty upstream packages cause build drift, unverified transitive upgrades, and irreproducible binary generation across heterogeneous worker nodes.

**WHEN TO APPLY**:
Production Go applications utilizing performance-critical components (`vellum`, `mmap`, `roaring`) where upstream maintainers fail to cut releases for new Go runtime features or have outstanding memory-safety vulnerabilities.

**VERIFIED IMPLEMENTATION PATTERN**:
```text
// go.mod snippet
module github.com/vcaesar/riot

go 1.26.0

require (
	github.com/blevesearch/vellum v1.2.1
	github.com/vcaesar/bluge_segment_api v1.2.5
	github.com/vcaesar/ice v1.6.6
)

// Invariant: Replace blevesearch/vellum with the optimized, high-throughput fork
replace github.com/blevesearch/vellum => github.com/zedsearch/vellum v1.2.3
```

**NEGATIVE CONSTRAINT**:
```text
// ANTI-PATTERN: Directly importing an unofficial fork path throughout all codebase files
// imports "github.com/zedsearch/vellum" in 50+ source files, breaking drop-in API compatibility
// and preventing consumers from swapping upstream implementations via standard module semantics.
```

**VERIFICATION METHOD**:
Run `go mod verify` in CI pipeline and enforce strict dependency graph validation:
```bash
go mod graph | grep "blevesearch/vellum" | grep -v "zedsearch/vellum" && exit 1 || exit 0
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:26.039Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794266039",
    "title": "Upstream Module Divergence Containment via Go `replace` Directive",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vcaesar/riot",
    "source_uri": "https://github.com/vcaesar/riot",
    "source_version": "HEAD",
    "content_hash": "05490a72611225efb66e18c001fa6a51d2937cda1ce6288814cddc11278dca7b"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:26.039Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "fbbe323061bfe33ffa792578075bc6f821ece5c001834a5611e2c882c47d8f4f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
