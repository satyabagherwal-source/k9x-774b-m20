# Candidate Directive: [CD-VPB9] fix TestServerGETBodyIgnored race and make it assert the discard

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/opa",
  "source_url": "https://github.com/open-policy-agent/opa",
  "source_version": "11b78e24",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T15:46:01.317Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-opa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/opa](https://github.com/open-policy-agent/opa) (Revision: `11b78e24`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T15:46:01.317Z`  
> **Learning ID**: `learn-github-open-policy-agent-opa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `v1/server/middleware_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-policy-agent/opa. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5166e688`: server: fix TestServerGETBodyIgnored race and make it assert the discard. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `v1/server/middleware_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	const body = `{"input": "dropped"}`
	f := newFixture(t, func(s *Server) { s.WithMetrics(echoBodyMetrics{}) })

	for _, chain := range []struct {
		name    string
		handler http.Handler
		{"main", f.server.Handler},
		{"diagnostic", f.server.DiagnosticHandler},
	} {
		for _, tc := range []struct {
			method string
			want   string
		}{
			{http.MethodPost, body},
			{http.MethodGet, ""},
			{http.MethodDelete, ""},
		} {
			t.Run(chain.name+"/"+tc.method, func(t *testing.T) {
				t.Parallel()

				req := httptest.NewRequest(tc.method, "/echo", strings.NewReader(body))
				rec := httptest.NewRecorder()
				chain.handler.ServeHTTP(rec, req)

				if rec.Code != http.StatusOK || rec.Body.String() != tc.want {
					t.Errorf("got %d %q, want %d %q", rec.Code, rec.Body.String(), http.StatusOK, tc.want)
				}
			})
		}
}
// echoBodyMetrics registers a handler that echoes the request body. A metrics
// provider is the only way to put a handler on both the main and the
// diagnostic router.
type echoBodyMetrics struct{}
func (echoBodyMetrics) RegisterEndpoints(registrar func(path, method string, handler http.Handler)) {
	echo := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	f := newFixture(t)
	tests := []struct {
		name, path string
		exec       func(req *http.Request, code int, resp string, opts ...executeOpts) error
		{"main", "/v1/data/test", f.executeRequest},
		{"diagnostic", "/health", f.executeDiagnosticRequest},
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			t.Parallel()
			req := httptest.NewRequest(http.MethodGet, tc.path, strings.NewReader(`{"input": "dropped"}`))
			if err := tc.exec(req, http.StatusOK, `{}`); err != nil {
				t.Fatal(err)
			}
		})
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5166e688` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T15:46:01.316Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796831161316",
    "title": "fix TestServerGETBodyIgnored race and make it assert the discard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/opa",
    "source_uri": "https://github.com/open-policy-agent/opa",
    "source_version": "HEAD",
    "content_hash": "d45372ec39e6f807d043d3bbd562c5316c98a0ac6ea185ad78df5dd733a543d4"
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
        "Harvested/verified timestamp recorded: 2026-12-09T15:46:01.316Z"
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
  "auth_token": "245310b473f312b6a25d1a23890847f49e0f49e01e0cf53d064e72cb59b97ea2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
