# Candidate Directive: [CD-MGHV] High-Bit-Depth Display Buffer Quantization Prevention

<!-- PROVENANCE_START
{
  "source_repository": "wcandillon/react-native-skia",
  "source_url": "https://github.com/Shopify/react-native-skia",
  "source_version": "8fae13fa",
  "license": "MIT",
  "timestamp": "2026-12-20T10:35:16.867Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wcandillon-react-native-skia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wcandillon/react-native-skia](https://github.com/Shopify/react-native-skia) (Revision: `8fae13fa`).  
> **License**: MIT | **Timestamp**: `2026-12-20T10:35:16.867Z`  
> **Learning ID**: `learn-github-wcandillon-react-native-skia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
// causing extreme banding in low-contrast gradients.
```

**VERIFICATION METHOD**:
Automated GPU pipeline inspector test verifying `VkFormat` on Android devices: assert that the swapchain surface format is `VK_FORMAT_A2R10G10B10_UNORM_PACK32` when high bit depth is requested.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:35:16.867Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797762916867",
    "title": "High-Bit-Depth Display Buffer Quantization Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wcandillon/react-native-skia",
    "source_uri": "https://github.com/Shopify/react-native-skia",
    "source_version": "HEAD",
    "content_hash": "b98b23cacf6d50944737adc8a1b784e0b0fe309ab6cd7183095ee158acfb4f49"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:35:16.867Z"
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
  "auth_token": "e6a9f0c6e9abbb311d27d093765a185a9d3957ae7d8ce585c252e3a18605b783"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
