# Candidate Directive: [CD-P87S] Masked Authorization Header Mutation at Network Ingestion Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "argoproj/argo-events",
  "source_url": "https://github.com/argoproj/argo-events",
  "source_version": "a5d4b427",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T08:57:47.224Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-argoproj-argo-events",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj/argo-events](https://github.com/argoproj/argo-events) (Revision: `a5d4b427`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T08:57:47.224Z`  
> **Learning ID**: `learn-github-argoproj-argo-events`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Immediately after authentication tokens or basic authorization headers are verified at an ingress handler boundary, the inbound HTTP request header `Authorization` MUST be explicitly overwritten with an obfuscated sentinel value (`*** Masked Auth Secret ***`) before passing the request pointer downstream to child routers or event dispatchers.

**WHY**:
In event-driven architectures, HTTP request contexts, headers, and metadata are routinely serialized into telemetry streams, CloudEvent attributes, error log dumps, or distributed tracing spans. Allowing the raw `Authorization` header to persist in the request object causes credential leakage across subsequent pipeline stages and persistent storage.

**WHEN TO APPLY**:
Every HTTP webhook listener, reverse proxy, or API gateway that receives authenticated client requests and logs or forwards raw request metadata.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted and generalized from pkg/eventsources/common/webhook/webhook.go
package webhook

import (
	"crypto/subtle"
	"net/http"
)

func AuthenticateAndSanitize(next http.HandlerFunc, expectedToken string) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		authHeader := r.Header.Get("Authorization")
		if authHeader == "" {
			http.Error(w, "Unauthorized", http.StatusUnauthorized)
			return
		}

		// Constant-time validation prevents timing side-channels
		if subtle.ConstantTimeCompare([]byte(authHeader), []byte(expectedToken)) != 1 {
			http.Error(w, "Unauthorized", http.StatusUnauthorized)
			return
		}

		// SANITIZE: Destroy the credential from the request structure before downstream execution
		r.Header.Set("Authorization", "*** Masked Auth Secret ***")

		next(w, r)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Forwards raw request with Authorization header intact
func DangerousPassThrough(next http.HandlerFunc) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		// Validates token...
		// FAILS to scrub the header: Downstream dispatchers or loggers will serialize token
		next(w, r)
	}
}
```

**VERIFICATION METHOD**:
Automated integration test asserting that downstream handlers receive the redacted token:
```go
func TestAuthHeaderScrubbed(t *testing.T) {
	handler := AuthenticateAndSanitize(func(w http.ResponseWriter, r *http.Request) {
		assert.Equal(t, "*** Masked Auth Secret ***", r.Header.Get("Authorization"))
	}, "Bearer secret-token-xyz")

	req := httptest.NewRequest("POST", "/webhook", nil)
	req.Header.Set("Authorization", "Bearer secret-token-xyz")
	w := httptest.NewRecorder()

	handler(w, req)
	assert.Equal(t, http.StatusOK, w.Code)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:57:47.224Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670667224",
    "title": "Masked Authorization Header Mutation at Network Ingestion Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "argoproj/argo-events",
    "source_uri": "https://github.com/argoproj/argo-events",
    "source_version": "HEAD",
    "content_hash": "fb2f2293e6eedf2be71679c42c32d5991e82ebf182b225c7f0e3088408bbf9ef"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:57:47.224Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c3fdcb777f903da714e0bfcb03e5d08b7379cc346c9bfd8f46da5143df734231"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
