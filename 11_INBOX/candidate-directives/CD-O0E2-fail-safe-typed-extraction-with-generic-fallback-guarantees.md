# Candidate Directive: [CD-O0E2] Fail-Safe Typed Extraction with Generic Fallback Guarantees

<!-- PROVENANCE_START
{
  "source_repository": "authelia/authelia",
  "source_url": "https://github.com/authelia/authelia",
  "source_version": "82982248",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:33.530Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-authelia-authelia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authelia/authelia](https://github.com/authelia/authelia) (Revision: `82982248`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:33.530Z`  
> **Learning ID**: `learn-github-authelia-authelia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When retrieving identity models or principal claims from external or cached backing providers (`UserProvider`, cache, directory) within authentication flows, accessors MUST utilize generic type-safe safety wrappers that guarantee non-nil struct delivery even under network failure, backend dropouts, or anonymous unauthenticated sessions. Callers MUST NOT dereference naked pointers returned from external lookup pipelines without invariant fallback encapsulation.

**WHY**:
In web authentication architectures, proxy verification endpoints `/api/verify` handle mixed streams of authenticated, invalid, expired, and explicitly anonymous requests. If downstream handlers consume raw pointers (`*UserDetails`) from provider layers, any edge-case failure (e.g., cache eviction race, anonymous session token, backend LDAP timeout) triggers a `nil` pointer dereference, causing an unrecoverable HTTP worker panic and bringing down upstream proxy authorization checks.

**WHEN TO APPLY**:
Apply to all context extraction routines, user-detail pipelines, and middleware-to-handler data pass-through logic in Go backends.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/authentication/util.go

// MustGetUserDetailsExtendedSafe returns the extended details for the given username,
// always returning a usable value even on error.
func MustGetUserDetailsExtendedSafe(username string, provider UserProvider) (details UserDetailsExtended, err error) {
	return mustGetSafe(username, provider.GetDetailsExtended, UserDetailsExtended{UserDetails: &UserDetails{}})
}

// Generic safe getter enforcing the fallback guarantee across any identity model
func mustGetSafe[T any](username string, get func(username string) (*T, error), fallback T) (value T, err error) {
	// Anonymous sessions have no username; exit immediately without querying backends
	if username == "" {
		return fallback, nil
	}

	var result *T
	if result, err = get(username); result == nil {
		// Guarantees caller receives valid struct memory even when error is non-nil
		return fallback, err
	}

	return *result, err
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct dereference of external provider returns
func BadGetUserDetails(username string, provider UserProvider) UserDetails {
	details, err := provider.GetDetails(username)
	if err != nil {
		// Log error, but if detail is nil, dereference panics!
		return *details // PANIC: runtime error: invalid memory address or nil pointer dereference
	}
	return *details
}
```

**VERIFICATION METHOD**:
Execute property-based assertions passing empty strings and provider error simulators to ensure zero-panic guarantees:
```go
func TestMustGetSafeInvariant(t *testing.T) {
	mockProvider := &ErrorMockProvider{} // Always returns (nil, ErrBackendTimeout)
	
	details, err := MustGetUserDetailsSafe("alice", mockProvider)
	require.ErrorIs(t, err, ErrBackendTimeout)
	require.NotPanics(t, func() {
		_ = details.Username
		_ = details.Groups
	})

	anonDetails, err := MustGetUserDetailsSafe("", mockProvider)
	require.NoError(t, err)
	require.Equal(t, "", anonDetails.Username)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:33.530Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794273530",
    "title": "Fail-Safe Typed Extraction with Generic Fallback Guarantees",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "authelia/authelia",
    "source_uri": "https://github.com/authelia/authelia",
    "source_version": "HEAD",
    "content_hash": "adabd1c46cb97d024e44aabab22f2ff889287897965cf86aa539cbb7c9f4ad3a"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:33.530Z"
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
  "auth_token": "8186cbcdfcb2597e48fd7dde9620383c6814d03fcdd7aa5c69cf85366f25ded0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
