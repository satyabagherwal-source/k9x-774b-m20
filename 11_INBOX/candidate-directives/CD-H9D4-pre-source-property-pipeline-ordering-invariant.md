# Candidate Directive: [CD-H9D4] Pre-Source Property Pipeline Ordering Invariant

<!-- PROVENANCE_START
{
  "source_repository": "lottie-react-native/lottie-react-native",
  "source_url": "https://github.com/lottie-react-native/lottie-react-native",
  "source_version": "5450bcfc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:57:36.041Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lottie-react-native-lottie-react-native",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lottie-react-native/lottie-react-native](https://github.com/lottie-react-native/lottie-react-native) (Revision: `5450bcfc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:57:36.041Z`  
> **Learning ID**: `learn-github-lottie-react-native-lottie-react-native`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Verify using an automated XCTest/Robolectric test that mounts a `.lottie` container with embedded PNG/JPEG bitmap assets and toggles `renderMode` concurrently:
```swift
func testDotLottieImagesPersistAcrossRenderModeTransitions() {
    let containerView = ContainerView()
    containerView.setRenderMode("SOFTWARE")
    containerView.setSourceDotLottieURI("test_archive_with_images.lottie")
    XCTAssertTrue(containerView.hasExtractedBitmaps(), "Bitmaps must be present after initial load")
    
    // Mutation must maintain bitmap integrity
    containerView.setRenderMode("HARDWARE")
    XCTAssertTrue(containerView.hasExtractedBitmaps(), "Bitmaps must not be dropped when renderMode switches")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:57:36.038Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798192656038",
    "title": "Pre-Source Property Pipeline Ordering Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lottie-react-native/lottie-react-native",
    "source_uri": "https://github.com/lottie-react-native/lottie-react-native",
    "source_version": "HEAD",
    "content_hash": "43da9d4f71910a6dec80f59e8e270972988658394dbec4a5869d7c246e0b3d76"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:57:36.038Z"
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
  "auth_token": "102a25613f93494af256caffc7a90e744fc9b6009f809100f59f47448f7243ef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
