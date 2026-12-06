# Candidate Directive: [CD-UWDC] Dynamic Class Verification for ProGuard / R8 Obfuscation Defense

<!-- PROVENANCE_START
{
  "source_repository": "invertase-react-native-firebase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T17:18:21.627Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-invertase-react-native-firebase-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T17:18:21.627Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When cross-platform native SDKs conditionally detect peer frameworks or optional packages via reflection (`Class.forName`), they MUST NOT pass static string literals directly to `Class.forName()`. Reflection calls MUST construct class names dynamically (e.g., via segmented string concatenation) and wrap calls in explicit `ClassNotFoundException` / `NoClassDefFoundError` guards to prevent ProGuard / R8 shrinkers from dead-code stripping or forcing hard dependencies.

**WHY**:
Modern Android optimization engines (R8/ProGuard) detect literal arguments inside `Class.forName("com.facebook.react.devsupport.DevSupportManagerImpl")` at compile time. R8 will either fail the build if the target optional library is absent, or mark the class as reachable and prevent tree-shaking, ballooning APK sizes and introducing runtime binary incompatibilities.

**WHEN TO APPLY**:
Android Kotlin/Java codebases that detect optional runtime modules (Expo, Flutter, React Native dev support) or compile-time optional SDK extensions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Kotlin implementation: Evading R8 static analysis while safely probing classes
@JvmStatic
fun hasPackageClass(
  packageName: String?,
  className: String?,
): java.lang.Boolean {
  if (packageName.isNullOrEmpty() || className.isNullOrEmpty()) {
    return java.lang.Boolean.FALSE
  }
  // Construct dynamic string via StringBuilder to prevent ProGuard/R8
  // from resolving the class target statically during ahead-of-time shrinking.
  val fullName = java.lang.StringBuilder(packageName)
    .append(".")
    .append(className)
    .toString()

  return try {
    Class.forName(fullName)
    java.lang.Boolean.TRUE
  } catch (_: ClassNotFoundException) {
    java.lang.Boolean.FALSE
  } catch (_: NoClassDefFoundError) {
    java.lang.Boolean.FALSE
  } catch (_: Exception) {
    java.lang.Boolean.FALSE
  }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct literal invocation triggering aggressive R8 optimizations
@JvmStatic
fun hasDevSupport(): Boolean {
  return try {
    // ProGuard sees this exact string and either breaks compilation if React DevSupport is
    // omitted in release variants, or keeps unnecessary debug symbols in the release APK!
    Class.forName("com.facebook.react.devsupport.DevSupportManagerImpl") != null

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T17:18:21.791Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796577501791",
    "title": "Dynamic Class Verification for ProGuard / R8 Obfuscation Defense",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase-react-native-firebase-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "096ddd9ce0fe656cedaa7ab62d4309a49568e118ccfe097fec503ae6d550c287"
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
        "Harvested/verified timestamp recorded: 2026-12-06T17:18:21.791Z"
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
  "auth_token": "6e0b3ad6afbd0b029af62aea00ffddd5e1ebaab33684929d66744d31fb8d2a29"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
