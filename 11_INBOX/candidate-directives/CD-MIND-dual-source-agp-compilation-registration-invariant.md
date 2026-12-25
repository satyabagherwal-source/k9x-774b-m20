# Candidate Directive: [CD-MIND] Dual-Source AGP Compilation Registration Invariant

<!-- PROVENANCE_START
{
  "source_repository": "lottie-react-native-lottie-react-native-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:01:41.184Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lottie-react-native-lottie-react-native-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lottie-react-native-lottie-react-native-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:01:41.184Z`  
> **Learning ID**: `LEARN-EVO-lottie-react-native-lottie-react-native-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When building hybrid Android libraries targeting dual architectures (e.g., React Native Paper vs. Fabric) where architecture-dependent code is split into discrete directories (`src/newarch`, `src/oldarch`), build scripts MUST explicitly register these paths in BOTH `java.srcDirs` AND `kotlin.srcDirs` within the Gradle sourceSet configuration.

**WHY**:
Starting with Android Gradle Plugin (AGP) 7.x/8.x, AGP uses built-in Kotlin compilation integration. The Kotlin compilation daemon only inspects source roots explicitly registered in `sourceSets.main.kotlin.srcDirs`. If paths are appended solely to `sourceSets.main.java.srcDirs`, the Kotlin compiler may compile legacy Java-interop files while failing to discover architecture-specific Kotlin classes, causing unresolved reference failures during CI release packaging (`assembleRelease`), or vice-versa depending on the active build flavor.

**WHEN TO APPLY**:
Any Android multi-variant, dual-architecture, or hybrid Kotlin/Java library where dynamic source inclusion is controlled via flags (e.g., `isNewArchitectureEnabled()`).

**VERIFIED IMPLEMENTATION PATTERN**:
```groovy
// packages/core/android/build.gradle
android {
    sourceSets {
        main {
            if (isNewArchitectureEnabled()) {
                // Must register simultaneously to both Java and Kotlin compiler pipelines
                java.srcDirs += ['src/newarch', "${project.buildDir}/generated/source/codegen/java"]
                kotlin.srcDirs += ['src/newarch']
            } else {
                java.srcDirs += ['src/oldarch']
                kotlin.srcDirs += ['src/oldarch']
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```groovy
// DEFECT: Registration restricted to java.srcDirs alone
if (isNewArchitectureEnabled()) {
    // AGP's Kotlin compiler task skips these paths, failing with 'Unresolved reference: LottieAnimationViewManager'
    java.srcDirs += ['src/newarch']
}
```

**VERIFICATION METHOD**:
Execute a Gradle dry-run verification task checking the exact input file sets of `compileReleaseKotlin`:
```bash
./gradlew :packages:core:compileReleaseKotlin --dry-run
# Automated check in CI:
./gradlew :packages:core:sourceSets | grep -A 5 "main Kotlin sources" | grep "src/newarch"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:01:41.352Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798192901352",
    "title": "Dual-Source AGP Compilation Registration Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lottie-react-native-lottie-react-native-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b0425d91e28704d6e2cf463e6ed83d5a1942971a9aa3ea3ccbd7b6f9176b1c96"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:01:41.352Z"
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
  "auth_token": "300ba9e66ee343a32072f1e58ab0f5b827d369b89f31660105e6eacecb78ae05"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
