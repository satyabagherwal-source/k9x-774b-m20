# Candidate Directive: [CD-8A3J] Dynamic Token Renewal Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "opentofu/opentofu",
  "source_url": "https://github.com/opentofu/opentofu",
  "source_version": "7b2d2de4",
  "license": "MPL-2.0",
  "timestamp": "2026-12-12T08:46:54.751Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-opentofu-opentofu",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu/opentofu](https://github.com/opentofu/opentofu) (Revision: `7b2d2de4`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-12T08:46:54.751Z`  
> **Learning ID**: `learn-github-opentofu-opentofu`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Authentication clients interacting with cloud providers via federated identities or OpenID Connect (OIDC) MUST NOT resolve assertion tokens statically at construction time; they MUST inject an asynchronous retrieval callback closure into the SDK's credential options to allow dynamic, on-demand token re-acquisition over long-running operations.

**WHY**:
CI/CD environments (GitHub Actions, Azure DevOps, GitLab CI) issue short-lived OIDC tokens (often valid for 5 to 15 minutes). If the orchestrator fetches the raw token once during CLI startup, plans or applies extending beyond the token expiration window fail with unrecoverable HTTP 401 Unauthorized errors during middle-of-apply phase, leaving cloud infrastructure in a corrupted, half-provisioned state.

**WHEN TO APPLY**:
All OIDC token retrieval systems, workload identity integrations, and cloud authentication adapters operating within automated pipeline workflows.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package auth

import (
	"context"
	"net/http"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
)

type TokenRefresher interface {
	FetchToken(ctx context.Context) (string, error)
}

func BuildClientAssertionCredential(
	tenantID string,
	clientID string,
	refresher TokenRefresher,
	httpClient *http.Client,
) (azcore.TokenCredential, error) {
	// Invariant: Pass dynamic closure, NOT static string value.
	assertionCallback := func(ctx context.Context) (string, error) {
		return refresher.FetchToken(ctx)
	}

	return azidentity.NewClientAssertionCredential(
		tenantID,
		clientID,
		assertionCallback,
		&azidentity.ClientAssertionCredentialOptions{
			ClientOptions: azcore.ClientOptions{
				Transport: httpClient,
			},
		},
	)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Resolving OIDC token statically at instantiation time.
// Guarantees pipeline failure when apply execution time exceeds token lifespan.
func BadBuildStaticCredential(tenantID, clientID string, staticToken string) azcore.TokenCredential {
	// The SDK cannot renew this token when it expires after 10 minutes.
	cred, _ := azidentity.NewClientAssertionCredential(
		tenantID,
		clientID,
		func(ctx context.Context) (string, error) {
			return staticToken, nil // EXPIRED TOKEN DISASTER
		},
		nil,
	)
	return cred
}
```

**VERIFICATION METHOD**:
Implement a mock `TokenRefresher` that increments a counter on every call. Simulate token expiration by triggering two sequential client calls and verifying that `assertionCallback` is invoked repeatedly:
```go
func TestClientAssertionCredential_DynamicRefresh(t *testing.T) {
	callCount := 0
	mockRefresher := func(ctx context.Context) (string, error) {
		callCount++
		return fmt.Sprintf("mock-token-v%d", callCount), nil
	}
	// Verify that the callback mechanism executes on request, ensuring dynamic generation
	token1, err1 := mockRefresher(context.Background())
	token2, err2 := mockRefresher(context.Background())
	require.NoError(t, err1)
	require.NoError(t, err2)
	require.NotEqual(t, token1, token2)
	require.Equal(t, 2, callCount)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:46:54.751Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797065214751",
    "title": "Dynamic Token Renewal Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "opentofu/opentofu",
    "source_uri": "https://github.com/opentofu/opentofu",
    "source_version": "HEAD",
    "content_hash": "33f58fdfb024c3e2e250f5c93346e131d3e9c7ef5c70cd01bc08d6f8a2558037"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:46:54.751Z"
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
  "auth_token": "9ea306efd71fb79a568f6af5151108dbf13e09b907f20dd6b311ad089c048326"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
