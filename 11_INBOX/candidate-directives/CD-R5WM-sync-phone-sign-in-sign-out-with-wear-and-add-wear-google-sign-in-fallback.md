# Candidate Directive: [CD-R5WM] sync phone sign-in/sign-out with Wear and add Wear Google sign-in fallback

<!-- PROVENANCE_START
{
  "source_repository": "joreilly/Confetti",
  "source_url": "https://github.com/joreilly/Confetti",
  "source_version": "5ddbb39b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T13:06:51.430Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-joreilly-confetti",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [joreilly/Confetti](https://github.com/joreilly/Confetti) (Revision: `5ddbb39b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T13:06:51.430Z`  
> **Learning ID**: `learn-github-joreilly-confetti`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `shared/src/androidMain/kotlin/dev/johnoreilly/confetti/account/SignInProcess.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in joreilly/Confetti. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d68edfaa`: sync phone sign-in/sign-out with Wear and add Wear Google sign-in fallback. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `shared/src/androidMain/kotlin/dev/johnoreilly/confetti/account/SignInProcess.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.credentials.CredentialOption
import androidx.credentials.GetCredentialResponse
import androidx.credentials.exceptions.ClearCredentialException
     * When using [GetGoogleIdOption], it tries previously authorized accounts first and falls back to
     * all Google accounts on the device if none are authorized yet.
        val result = try {
            getCredential(activityContext)
            return false
            return false
            return false
        }

        val idToken = when (val credential = result.credential) {
            is GoogleIdTokenCredential -> credential.idToken
            is CustomCredential -> GoogleIdTokenCredential.createFrom(credential.data).idToken
            else -> {
                println("Unknown auth $credential")
                return false
            }
        }
        return authentication.signIn(idToken) == SignInSuccess
    }

    private suspend fun getCredential(activityContext: Context): GetCredentialResponse {
        if (useSignInWithGoogle) {
            return requestCredential(
                activityContext,
                GetSignInWithGoogleOption.Builder(webClientId).build(),
            )
        }
   
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        val googleAuthOption = if (useSignInWithGoogle) {
            GetSignInWithGoogleOption.Builder(webClientId)
                .build()
        } else {
            GetGoogleIdOption.Builder()
                .setFilterByAuthorizedAccounts(true)
                .setServerClientId(webClientId)
                .build()
        }

        val request: GetCredentialRequest = GetCredentialRequest.Builder()
            .addCredentialOption(googleAuthOption)
            .build()

        try {
            val result = credentialManager.getCredential(
                context = activityContext,
                request = request
            )

            val credential = result.credential

            when {
                credential is GoogleIdTokenCredential -> {
                    return authentication.signIn(credential.idToken) == SignInSuccess
                }

                credential is CustomCredential -> {
                    val googleIdTokenCredential = GoogleIdTokenCredential
                        .createFrom(credential.data)
                    return authentication.signIn(googleIdTokenCredential.idToken) == SignInSuccess
                }

                else -> 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d68edfaa` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T13:06:51.428Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796735211428",
    "title": "sync phone sign-in/sign-out with Wear and add Wear Google sign-in fallback",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "joreilly/Confetti",
    "source_uri": "https://github.com/joreilly/Confetti",
    "source_version": "HEAD",
    "content_hash": "a5d4c0e13cbd0bcbe62a7e204a114eaa89e13909355d399a61cd831241d3b398"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T13:06:51.428Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4f660b4f6416d30d0a69e33e41797a4be597697e89034f71505d41ec6717e83d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
