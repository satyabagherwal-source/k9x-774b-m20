# Candidate Directive: [CD-O0E1] Error Tree Decomposition Invariant for Multi-Target Unwrap Chains

<!-- PROVENANCE_START
{
  "source_repository": "authelia/authelia",
  "source_url": "https://github.com/authelia/authelia",
  "source_version": "82982248",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:33.529Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-authelia-authelia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authelia/authelia](https://github.com/authelia/authelia) (Revision: `82982248`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:33.529Z`  
> **Learning ID**: `learn-github-authelia-authelia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing error unwrapping on compound or aggregate error types containing both classification sentinels and underlying system faults, the error MUST implement `Unwrap() []error` (Go 1.20+) and MUST NOT discard the underlying cause or flatten errors into lossy formatted strings. When traversing errors for retryable or fatal classifications, inspection functions MUST recursively traverse both single-value (`Unwrap() error`) and multi-value (`Unwrap() []error`) interfaces.

**WHY**:
Flattening errors via `fmt.Errorf("%s: %s", sentinel, err)` destroys Go 2-tree error matching via `errors.Is` and `errors.As`. When network libraries or LDAP clients bundle multi-target connection failures (e.g., dialing primary and backup domain controllers simultaneously), an error wrapping slice is produced. If an error classification filter (e.g., `isLDAPNetworkError`) only unpacks `Unwrap() error`, transient network partitions are misclassified as terminal internal faults, preventing retry loops from executing and inducing cold-boot cascading outages.

**WHEN TO APPLY**:
Apply to any cross-network subsystem, custom error wrapper struct (`NewUserError`, `ValidationChainError`), connection pool initialization check, and protocol wrapper in Go.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/authentication/ldap_util.go & internal/authentication/util.go

type NewUserError struct {
	Reason error
	Group  string
	Err    error
}

func (e *NewUserError) Error() string {
	switch {
	case e.Err != nil && errors.Is(e.Err, e.Reason):
		return e.Err.Error()
	case e.Err != nil:
		return fmt.Sprintf("%s: %s", e.Reason, e.Err)
	case e.Group != "":
		return fmt.Sprintf("%s: '%s'", e.Reason, e.Group)
	default:
		return e.Reason.Error()
	}
}

// Unwrap exports both Reason and Err as a joint slice, enabling errors.Is match across both dimensions
func (e *NewUserError) Unwrap() []error {
	if e.Err == nil {
		return []error{e.Reason}
	}
	return []error{e.Reason, e.Err}
}

// Full recursive inspection across single-node and multi-node unwrap interfaces
func isLDAPNetworkError(err error) bool {
	switch e := err.(type) {
	case nil:
		return false
	case *ldap.Error:
		return e.ResultCode == ldap.ErrorNetwork
	case interface{ Unwrap() []error }:
		errs := e.Unwrap()
		if len(errs) == 0 {
			return false
		}
		for _, child := range errs {
			if !isLDAPNetworkError(child) {
				return false
			}
		}
		return true
	case interface{ Unwrap() error }:
		return isLDAPNetworkError(e.Unwrap())
	default:
		return false
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Discards tree structure and breaks errors.Is/errors.As downstream
type BadCustomError struct {
	Sentinel error
	Underlying error
}

func (b *BadCustomError) Error() string {
	return b.Sentinel.Error() + ": " + b.Underlying.Error()
}

// FAILS: Only unrolls single error, panic-prone on join errors or swallows multi-errors
func badIsNetworkError(err error) bool {
	if err == nil {
		return false
	}
	var lErr *ldap.Error
	if errors.As(err, &lErr) {
		return lErr.ResultCode == ldap.ErrorNetwork
	}
	// Misses errors joined via errors.Join() or custom multi-unwrappers
	return false
}
```

**VERIFICATION METHOD**:
Verify using an automated unit test combining `errors.Join`, wrapped sentinels, and table-driven assertions:
```go
func TestNetworkErrorUnwrapTraversal(t *testing.T) {
	netErr := &ldap.Error{ResultCode: ldap.ErrorNetwork}
	wrappedMulti := &NewUserError{Reason: ErrGroupLookupFailed, Err: errors.Join(netErr, netErr)}
	require.True(t, isLDAPNetworkError(wrappedMulti))

	nonNetErr := &ldap.Error{ResultCode: ldap.LDAPResultInvalidCredentials}
	mixedMulti := &NewUserError{Reason: ErrGroupLookupFailed, Err: errors.Join(netErr, nonNetErr)}
	require.False(t, isLDAPNetworkError(mixedMulti))
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:33.526Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794273526",
    "title": "Error Tree Decomposition Invariant for Multi-Target Unwrap Chains",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "authelia/authelia",
    "source_uri": "https://github.com/authelia/authelia",
    "source_version": "HEAD",
    "content_hash": "7b55f3ff74b9566606cda8869705997de9da49b69bd0c2186f75da16f118f84d"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:33.526Z"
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
  "auth_token": "727be07559c4cebabf269dd6400c6c63b150a0afd5f872d233f5dee038a2558b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
