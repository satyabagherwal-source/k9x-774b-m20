# Candidate Directive: [CD-TAQ2] disable vd-lavc-dr and add GPU render compatibility mode for Mali blac

<!-- PROVENANCE_START
{
  "source_repository": "NihilDigit/piko",
  "source_url": "https://github.com/NihilDigit/piko",
  "source_version": "a136658f",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-16T06:49:58.154Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nihildigit-piko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NihilDigit/piko](https://github.com/NihilDigit/piko) (Revision: `a136658f`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-16T06:49:58.154Z`  
> **Learning ID**: `learn-github-nihildigit-piko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `app/src/main/kotlin/dev/piko/platform/AndroidPikoPlatform.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NihilDigit/piko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `73d98a79`: android): disable vd-lavc-dr and add GPU render compatibility mode for Mali black screen. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/main/kotlin/dev/piko/platform/AndroidPikoPlatform.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import dev.piko.ui.platform.PlatformToggle
import dev.piko.ui.screens.player.AndroidGpuCompat
    override val videoRenderCompatMode: PlatformToggle by lazy {
        object : PlatformToggle {
            private val prefs = context.getSharedPreferences(PLAYER_COMPAT_PREFS, Context.MODE_PRIVATE)
            private val state = MutableStateFlow(
                if (prefs.contains(KEY_VIDEO_RENDER_COMPAT_MODE)) {
                    prefs.getBoolean(KEY_VIDEO_RENDER_COMPAT_MODE, false)
                } else {
                    AndroidGpuCompat.shouldDefaultEnableRenderCompat()
                },
            )
            override val enabled: StateFlow<Boolean> = state.asStateFlow()

            override fun set(enabled: Boolean) {
                state.value = enabled
                prefs.edit().putBoolean(KEY_VIDEO_RENDER_COMPAT_MODE, enabled).apply()
            }
        }
    }

                MpvPreviewBackend(
                    MpvPlaybackBackend(
                        context,
                        preview = true,
                     
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
                MpvPreviewBackend(MpvPlaybackBackend(context, preview = true, keyframeStart = keyframeStart, hardwareDecoding = hardwareDecoding))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `73d98a79` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:49:58.152Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797403798152",
    "title": "disable vd-lavc-dr and add GPU render compatibility mode for Mali blac",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NihilDigit/piko",
    "source_uri": "https://github.com/NihilDigit/piko",
    "source_version": "HEAD",
    "content_hash": "ebe5a0d816b7abf6b4cb3ff0f0c86663ea23f7e9e486ddd6d7702e9a87c6ed93"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:49:58.152Z"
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
  "auth_token": "3f741b2bef6e269056ed65ccd12cdc5cd2ccc9f4a034c47e9deae69a03151987"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
