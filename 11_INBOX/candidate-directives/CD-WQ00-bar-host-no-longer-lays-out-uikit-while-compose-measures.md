# Candidate Directive: [CD-WQ00] bar host no longer lays out UIKit while Compose measures

<!-- PROVENANCE_START
{
  "source_repository": "MohamedRejeb/Calf",
  "source_url": "https://github.com/MohamedRejeb/Calf",
  "source_version": "b64a67a7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T20:21:06.336Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mohamedrejeb-calf",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MohamedRejeb/Calf](https://github.com/MohamedRejeb/Calf) (Revision: `b64a67a7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T20:21:06.336Z`  
> **Learning ID**: `learn-github-mohamedrejeb-calf`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `calf-ui/src/iosMain/kotlin/com/mohamedrejeb/calf/ui/navigation/AdaptiveBarHostUIViewController.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MohamedRejeb/Calf. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0b221ad7`: ui): bar host no longer lays out UIKit while Compose measures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `calf-ui/src/iosMain/kotlin/com/mohamedrejeb/calf/ui/navigation/AdaptiveBarHostUIViewController.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.runtime.snapshots.Snapshot
     * A change the containers must show now is applied right away, so what Compose lays out next
     * already gets the insets of the new bars. Everything is applied again at the end of the
     * main-thread turn, which also ends the generation.
     *
     * Not from inside a snapshot, where Compose is measuring or placing: applying lays the
     * containers out, the Compose view with them, and since Compose Multiplatform 1.13 that view
     * measures in `layoutSubviews` and throws when it already is measuring. Bars in a scaffold's
     * slots are composed there, so they wait for the end of the turn.
        // shortcut: a screen whose bars take another room than the previous screen's is laid out
        // once with the previous insets (the first frame of its transition); remember the insets
        // per arrangement of bars and start from those if that frame ever shows.
        if (immediate && hasAppliedBars && !Snapshot.isInSnapshot) applyNow()
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * A change the containers must show now is applied right away: an entering screen publishes its
     * bars while Compose lays it out, and its content, composed next in the same pass, then gets
     * the insets of those bars on its first frame instead of the previous screen's. Everything is
     * applied again at the end of the main-thread turn, which also ends the generation.
        if (immediate && hasAppliedBars) applyNow()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0b221ad7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T20:21:06.334Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797279666334",
    "title": "bar host no longer lays out UIKit while Compose measures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MohamedRejeb/Calf",
    "source_uri": "https://github.com/MohamedRejeb/Calf",
    "source_version": "HEAD",
    "content_hash": "9d605a86cc35391f7898ae28ea6dcb2788630d7cb55095d8257811374e9e7b6a"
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
        "Harvested/verified timestamp recorded: 2026-12-14T20:21:06.334Z"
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
  "auth_token": "99fc68818f350a306cf7dd4c455a72c7305be298bbdd3e894fff003c50b9a1f4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
