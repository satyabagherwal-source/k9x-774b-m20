# Candidate Directive: [CD-FRYL] Give firebase-crashlytics JVM, JS and Wasm targets and fix the messaging JS impo

<!-- PROVENANCE_START
{
  "source_repository": "GitLiveApp/firebase-kotlin-sdk",
  "source_url": "https://github.com/GitLiveApp/firebase-kotlin-sdk",
  "source_version": "3e85c14e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T00:22:10.509Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gitliveapp-firebase-kotlin-sdk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GitLiveApp/firebase-kotlin-sdk](https://github.com/GitLiveApp/firebase-kotlin-sdk) (Revision: `3e85c14e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T00:22:10.509Z`  
> **Learning ID**: `learn-github-gitliveapp-firebase-kotlin-sdk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitLiveApp/firebase-kotlin-sdk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8b55a533`: Give firebase-crashlytics JVM, JS and Wasm targets and fix the messaging JS import. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
session ID and analytics data reset do nothing, as the JS SDK has no equivalent, and carry `@UnsupportedOnJs`. Crashlytics has no client for the JVM, JS or wasmJs
at all: `firebase-crashlytics` still publishes those targets, with the Firebase Java SDK's no-op on the JVM and the module's own no-op on JS and wasmJs, so a shared module
that uses it compiles everywhere and reports from Android and Apple; every `FirebaseCrashlytics` member carries `@UnsupportedOnJs`. For a step-by-step walkthrough of moving Android SDK code
| &nbsp;&nbsp;of which compile everywhere but do nothing or fail on JS and Wasm (`@UnsupportedOnJs`)         |    41 |   1.3% |         1.4% |
The 41 `@UnsupportedOnJs` members are the whole `FirebaseCrashlytics` API (there is no Crashlytics JS SDK; the builders of its
custom keys work), the analytics session timeout, session ID and data reset, the auth custom domain, the
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
session ID and analytics data reset do nothing, as the JS SDK has no equivalent, and carry `@UnsupportedOnJs`. For a step-by-step walkthrough of moving Android SDK code
| &nbsp;&nbsp;of which compile everywhere but do nothing or fail on JS and Wasm (`@UnsupportedOnJs`)         |    21 |   0.7% |         0.7% |
The 21 `@UnsupportedOnJs` members are the analytics session timeout, session ID and data reset, the auth custom domain, the
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8b55a533` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T00:22:10.507Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796689330507",
    "title": "Give firebase-crashlytics JVM, JS and Wasm targets and fix the messaging JS impo",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GitLiveApp/firebase-kotlin-sdk",
    "source_uri": "https://github.com/GitLiveApp/firebase-kotlin-sdk",
    "source_version": "HEAD",
    "content_hash": "5268b90e90bd17c6bbc5d4c00aec521a72df21c38e630bae29291dc29620decd"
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
        "Harvested/verified timestamp recorded: 2026-12-08T00:22:10.507Z"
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
  "auth_token": "54980f12b6f093a1b72514c933fba2268fc6401ab6e5d5d80a88a5951d4751fa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
