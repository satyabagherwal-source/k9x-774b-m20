# Candidate Directive: [CD-MINC] Pre-Source Property Pipeline Ordering Invariant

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When binding declarative wrapper state to native stateful view engines (e.g., Lottie, Video, Canvas, WebGL), rendering configuration properties (`renderMode`, `hardwareAcceleration`, `colorFilters`, `cacheStrategy`) MUST be fully applied to the underlying view instance BEFORE ingesting or decoding the visual source payload (`sourceJson`, `sourceURL`, `.lottie` archive).

**WHY**:
Native multimedia and vector runtimes often initialize internal decode caches, sub-renderers, bitmap contexts, or Metal/OpenGL pipelines synchronously upon receiving the source buffer. If `source` is evaluated before `renderMode`, loading a cached `.lottie` container synchronously parses vector and image assets into the initial render pipeline (e.g., CoreAnimation layer tree). When `renderMode` is modified milliseconds later during the same transaction commit, the native engine tears down and recreates the rendering engine from its vector definition alone, discarding already-extracted raster image assets and causing critical visual regressions (blank screen, dropped layers, missing bitmap textures).

**WHEN TO APPLY**:
Apply to any cross-platform native bridge or UI view wrapper (React Native Fabric/Paper, Flutter Platform Views, MAUI, Web Components) wrapping complex underlying stateful renderers (Lottie, ExoPlayer, AVPlayer, Filament, Skia).

**VERIFIED IMPLEMENTATION PATTERN**:
```objc
// packages/core/ios/Fabric/LottieAnimationViewComponentView.mm
- (void)updateProps:(Props::Shared const &)props oldProps:(Props::Shared const &)oldProps
{
    const auto &oldLottieProps = *std::static_pointer_cast<LottieAnimationViewProps const>(_props);
    const auto &newLottieProps = *std::static_pointer_cast<LottieAnimationViewProps const>(props);

    // INVARIANT: Apply execution/render modes strictly BEFORE source evaluation.
    // A cached .lottie or complex vector parses synchronously; setting renderMode
    // after source ingestion forces an internal view rebuild that discards extracted assets.
    if (oldLottieProps.renderMode != newLottieProps.renderMode) {
        [_view setRenderMode:RCTNSStringFromString(newLottieProps.renderMode)];
    }

    if (oldLottieProps.sourceJson != newLottieProps.sourceJson) {
        [_view setSourceJson:RCTNSStringFromString(newLottieProps.sourceJson.c_str())];
    }

    if (oldLottieProps.sourceURL != newLottieProps.sourceURL) {
        [_view setSourceURL:RCTNSStringFromString(newLottieProps.sourceURL.c_str())];
    }

    [super updateProps:props oldProps:oldProps];
}
```

**NEGATIVE CONSTRAINT**:
```objc
// CRITICAL DEFECT: Source ingested first, subsequent property reinitializes view
if (oldLottieProps.sourceJson != newLottieProps.sourceJson) {
    [_view setSourceJson:RCTNSStringFromString(newLottieProps.sourceJson.c_str())];
}
// BUG: Changing renderMode here forces LottieAnimationView to re-parse from raw
// vector data, dropping memory-cached decoded sub-bitmaps from dotLottie archives.
if (oldLottieProps.renderMode != newLottieProps.renderMode) {
    [_view setRenderMode:RCTNSStringFromString(newLottieProps.renderMode)];
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:01:41.350Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798192901349",
    "title": "Pre-Source Property Pipeline Ordering Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lottie-react-native-lottie-react-native-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0b37286ac87268f8641eec774a469b0ace1753c91d2577baa639fc47b07f43bd"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:01:41.350Z"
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
  "auth_token": "af2a1ae882222fcff24a89f15cd2ac8749bd04d2cbc4ede9ee1f0b9398770771"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
