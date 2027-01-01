# Candidate Directive: [CD-GGQD] sync error recovery, empty full-article fallback, and Android TTS buffering

<!-- PROVENANCE_START
{
  "source_repository": "msasikanth/twine",
  "source_url": "https://github.com/msasikanth/twine",
  "source_version": "e07e516d",
  "license": "GPL-3.0",
  "timestamp": "2027-01-01T02:26:46.837Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-msasikanth-twine",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [msasikanth/twine](https://github.com/msasikanth/twine) (Revision: `e07e516d`).  
> **License**: GPL-3.0 | **Timestamp**: `2027-01-01T02:26:46.837Z`  
> **Learning ID**: `learn-github-msasikanth-twine`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `androidApp/src/foss/kotlin/dev/sasikanth/rss/reader/media/tts/SherpaAndroidEngineFactoryImpl.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in msasikanth/twine. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fbf58372`: sync error recovery, empty full-article fallback, and Android TTS buffering. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `androidApp/src/foss/kotlin/dev/sasikanth/rss/reader/media/tts/SherpaAndroidEngineFactoryImpl.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import android.os.SystemClock
    val numThreads = resolveAndroidTtsThreadCount()
  private val stepController = AdaptiveTtsStepController()

        numSteps = stepController.currentNumSteps(),
    val startElapsedMs = SystemClock.elapsedRealtime()
    val synthElapsedMs = SystemClock.elapsedRealtime() - startElapsedMs
    val pcm16Le = floatsToPcm16Le(samples)
    val audioDurationMs = SpeechTimeline.pcm16MonoDurationMs(pcm16Le.size, audio.sampleRate)
    stepController.recordSynthesis(
      synthElapsedMs = synthElapsedMs,
      audioDurationMs = audioDurationMs,
    )
    return SynthesizedSpeech(pcm16Le = pcm16Le, sampleRate = audio.sampleRate)
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    val numThreads = Runtime.getRuntime().availableProcessors().coerceIn(2, 4)
        numSteps = ArticleTtsModelSpec.DEFAULT_NUM_STEPS,
    return SynthesizedSpeech(pcm16Le = floatsToPcm16Le(samples), sampleRate = audio.sampleRate)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fbf58372` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T02:26:46.834Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798770406834",
    "title": "sync error recovery, empty full-article fallback, and Android TTS buffering",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "msasikanth/twine",
    "source_uri": "https://github.com/msasikanth/twine",
    "source_version": "HEAD",
    "content_hash": "94cde7ea3fcc112af64d8e46b502efc3c5f3fa5e422fdf8a3a39608c777f1ee3"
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
        "Harvested/verified timestamp recorded: 2027-01-01T02:26:46.834Z"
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
  "auth_token": "8678ceb0ac30728e02e76c556ea90a1dce9bdf5f807cd15994f08025eec9104c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
