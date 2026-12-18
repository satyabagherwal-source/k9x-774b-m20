# Candidate Directive: [CD-9XS5] Fold sduiDebug into the phone and Wear apps behind one Remote Config switch; sig

<!-- PROVENANCE_START
{
  "source_repository": "joreilly-confetti-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T17:22:06.357Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-joreilly-confetti-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [joreilly-confetti-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T17:22:06.357Z`  
> **Learning ID**: `LEARN-EVO-joreilly-confetti-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/android_wear_jvm.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in joreilly/Confetti. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6debadb3`: Fold sduiDebug into the phone and Wear apps behind one Remote Config switch; sign the templates channel. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/android_wear_jvm.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
      run: ./gradlew :androidApp:testDebugUnitTest :wearApp:testDebugUnitTest :tvApp:testDebugUnitTest :livery:android:testDebugUnitTest
      run: ./gradlew :androidApp:assembleDebug :wearApp:assembleDebug
    # A separate invocation: three apps' dex merges and packaging in one build (the phone and
    # Wear apps now carry Livery) ran the runner's 4 GB heap out.
    - name: Build TV
      run: ./gradlew :tvApp:assembleDebug
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
      run: ./gradlew :androidApp:testDebugUnitTest :wearApp:testDebugUnitTest :tvApp:testDebugUnitTest :wearApp:testSduiDebugUnitTest :livery:android:testDebugUnitTest
      run: ./gradlew :androidApp:assembleDebug :wearApp:assembleDebug :tvApp:assembleDebug
    # :livery builds on its own like any library; sduiDebug is the one app variant that includes it.
    # A separate invocation: three apps' dex merges in one build ran the runner's 4 GB heap out.
    - name: Build sduiDebug
      run: ./gradlew :livery:android:assembleDebug :androidApp:assembleSduiDebug

    # The Wear app's sduiDebug: its Livery slots draw each conference's Wear variants. On its own,
    # for the same reason.
    - name: Build Wear sduiDebug
      run: ./gradlew :wearApp:assembleSduiDebug
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6debadb3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T17:22:06.529Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797614526529",
    "title": "Fold sduiDebug into the phone and Wear apps behind one Remote Config switch; sig",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "joreilly-confetti-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7a8cb43aad4acff734ff4edddeef48ab575b106c8def811ca4d6cc7ac9fed647"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-18T17:22:06.530Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "c4f55efcc2d2b72bcc4f106f9b18beef8e3897ea77771ce3e95e71f2b670b9de"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
