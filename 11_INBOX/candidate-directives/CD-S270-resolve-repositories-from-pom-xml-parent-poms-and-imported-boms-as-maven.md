# Candidate Directive: [CD-S270] resolve repositories from pom.xml, parent POMs and imported BOMs as Maven

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "3485811d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T07:05:56.508Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `3485811d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T07:05:56.508Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/dependency/parser/java/pom/mirror_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aquasecurity/trivy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3fd6cca8`: java): resolve repositories from pom.xml, parent POMs and imported BOMs as Maven does. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/dependency/parser/java/pom/mirror_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"github.com/aquasecurity/trivy/pkg/set"
					logger:       logger,
					mirrors:      resolveMirrors(settingsMirrors, servers, nil),
					httpClient:   http.DefaultClient,
					notFoundPOMs: set.New[string](),
	// that the fetch falls back to the next trivy.yaml mirror on 404 or 429, that a
	// 429 is returned only when every mirror is rate-limited, and that a POM not found
	// or denied with a 403 in a mirror is not requested from it again, while a 503 is retried.
		refetch         bool                // fetch the same POM again after the first fetch
		{
			// The POM is fetched twice; the mirror that 404'd the first time is not requested again.
			name:           "trivy.yaml fallback: not found POM is not requested again",
			mirrorPatterns: []string{"*"},
			configMirrors:  map[string][]string{"mirror": {"dead", "chain"}},
			refetch:        true,
			wantHits:       map[string]int{"dead": 1, "chain": 2},
		},
		{
			// The POM is fetched twice; the mirror that returned 503 is requested again,
			// since it may have recovered.
			name:           "trivy.yaml fallback: POM failed with 503 is requested again",
			mirrorPatterns: []string{"*"},
			configMirrors:  map[string][]strin
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
					logger:     logger,
					mirrors:    resolveMirrors(settingsMirrors, servers, nil),
					httpClient: http.DefaultClient,
	// that the fetch falls back to the next trivy.yaml mirror on 404 or 429, and that a
	// 429 is returned only when every mirror is rate-limited.
				"repo1":   newServer("repo1", http.StatusOK, ""),
				"mirror":  newServer("mirror", http.StatusOK, ""),
				"chain":   newServer("chain", http.StatusOK, ""),
				"dead":    newServer("dead", http.StatusNotFound, ""),
				"limited": newServer("limited", http.StatusTooManyRequests, ""),
				"broken":  newServer("broken", http.StatusOK, "not a pom"),
				"limit2":  newServer("limit2", http.StatusTooManyRequests, ""),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3fd6cca8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T07:05:56.507Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796108756507",
    "title": "resolve repositories from pom.xml, parent POMs and imported BOMs as Maven",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "53e5568834a39c775f391aabf9e3753adf2111cd7b62b0272f312593d3d259a8"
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
        "Harvested/verified timestamp recorded: 2026-12-01T07:05:56.507Z"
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
  "auth_token": "82ca84722b4ffc97946717096944f26247d15163e3f9d8026695649131934346"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
