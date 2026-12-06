# Candidate Directive: [CD-T87T] Dynamic Class Verification for ProGuard / R8 Obfuscation Defense

<!-- PROVENANCE_START
{
  "source_repository": "invertase/react-native-firebase",
  "source_url": "https://github.com/invertase/react-native-firebase",
  "source_version": "a7d90e4d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T17:17:03.833Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-invertase-react-native-firebase",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase/react-native-firebase](https://github.com/invertase/react-native-firebase) (Revision: `a7d90e4d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T17:17:03.833Z`  
> **Learning ID**: `learn-github-invertase-react-native-firebase`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  } catch (e: Exception) {
    false
  }
}
```

**VERIFICATION METHOD**:
Execute an Android release build with `minifyEnabled true` and `shrinkResources true`. Verify via `dexdump` or APK Analyzer that classes probed by `hasPackageClass` are not retained when the containing module is unlinked, and verify no `ClassNotFoundException` crashes occur at runtime.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T17:17:03.833Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796577423833",
    "title": "Dynamic Class Verification for ProGuard / R8 Obfuscation Defense",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase/react-native-firebase",
    "source_uri": "https://github.com/invertase/react-native-firebase",
    "source_version": "HEAD",
    "content_hash": "0e725f1ed80f521b2fbb875c8d663f9e5613aeff9c6b7c5d5dbefe8c07a3f4e5"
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
        "Harvested/verified timestamp recorded: 2026-12-06T17:17:03.833Z"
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
  "auth_token": "2593cc5eef64f78c83eccb7bac8d3d61944adfcbf61af75d810b874d65982282"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
