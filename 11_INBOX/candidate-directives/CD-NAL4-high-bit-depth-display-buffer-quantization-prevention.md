# Candidate Directive: [CD-NAL4] High-Bit-Depth Display Buffer Quantization Prevention

<!-- PROVENANCE_START
{
  "source_repository": "shopify-react-native-skia-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:35:55.644Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shopify-react-native-skia-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shopify-react-native-skia-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:35:55.644Z`  
> **Learning ID**: `LEARN-EVO-shopify-react-native-skia-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When rendering high bit-depth Wide Gamut SDR or HDR graphics across hybrid mobile platforms, you **MUST NOT** use a 16-bit floating-point buffer (`RGBA16Float`) on Android. You **MUST** branch texture formats by OS: use `RGBA16Float` with extended sRGB color spaces on Apple platforms, and use packed 10-bit integer format `RGB10A2Unorm` (`kRGBA_1010102_SkColorType`) on Android.

**WHY**:
Android's system compositor (`SurfaceFlinger`) quantizes SDR `float16` buffers during display composition passes, destroying gradients and introducing visible banding artifacts. In contrast, `RGBA_1010102` hardware buffers retain full 10-bit precision throughout composition and enable direct scanout to 10-bit display panels without quantization.

**WHEN TO APPLY**:
Any native graphics engine targeting Android and iOS rendering high-dynamic-range, smooth gradients, or P3 Wide Gamut color profiles via Dawn, Vulkan, or Metal.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnskia/RNDawnUtils.h
#include "include/core/SkColorType.h"
#include "webgpu/webgpu_cpp.h"

#ifdef __APPLE__
static const SkColorType HighBitDepthColorType = kRGBA_F16_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat = wgpu::TextureFormat::RGBA16Float;
#else
// Android SurfaceFlinger preserves 10-bit unorm without quantizing
static const SkColorType HighBitDepthColorType = kRGBA_1010102_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat = wgpu::TextureFormat::RGB10A2Unorm;
#endif

inline wgpu::TextureFormat resolveTextureFormat(SkColorType colorType) {
  switch (colorType) {
    case kBGRA_8888_SkColorType:
      return wgpu::TextureFormat::BGRA8Unorm;
    case kRGBA_8888_SkColorType:
      return wgpu::TextureFormat::RGBA8Unorm;
    case kRGBA_F16_SkColorType:
      return wgpu::TextureFormat::RGBA16Float;
    case kRGBA_1010102_SkColorType:
      return wgpu::TextureFormat::RGB10A2Unorm;
    default:
#ifdef __APPLE__
      return wgpu::TextureFormat::BGRA8Unorm;
#else
      return wgpu::TextureFormat::RGBA8Unorm;
#endif
  }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Uniformly selecting RGBA16Float across all mobile targets
static const wgpu::TextureFormat HighBitDepthFormat = wgpu::TextureFormat::RGBA16Float;
// Result on Android: SurfaceFlinger drops color precision during composition,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:35:55.864Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797762955864",
    "title": "High-Bit-Depth Display Buffer Quantization Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "shopify-react-native-skia-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "416b19cf0d8315cdf93a2f9929cef3ed24c08872408d0848fa667e533a6f295e"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:35:55.864Z"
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
  "auth_token": "ac0bdb580a321f9b45c25ccfb04afadd23a3b7c0270b411f0d8daffa6ef29b59"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
