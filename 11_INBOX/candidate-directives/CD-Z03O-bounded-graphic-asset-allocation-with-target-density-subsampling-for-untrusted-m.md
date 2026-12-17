# Candidate Directive: [CD-Z03O] Bounded Graphic Asset Allocation with Target-Density Subsampling for Untrusted Manifests

<!-- PROVENANCE_START
{
  "source_repository": "komi-store/komi-store",
  "source_url": "https://github.com/komi-store/komi-store",
  "source_version": "efda5302",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:34:03.204Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-komi-store-komi-store",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store/komi-store](https://github.com/komi-store/komi-store) (Revision: `efda5302`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:34:03.204Z`  
> **Learning ID**: `learn-github-komi-store-komi-store`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, inspecting, and rendering graphic assets (such as application icons, badges, or preview images) extracted from third-party or untrusted local binary packages (e.g., APKs, AppImages, EXEs, DEBs), the system MUST enforce explicit byte-size limits, header-only dimension pre-decoding (`inJustDecodeBounds = true`), and downsample allocations to a bounded target density before instantiating in-memory bitmaps. The system MUST NOT decode raw raster streams directly into uncompressed display bitmaps.

**WHY**:
Malicious, legacy, or misconfigured external application binaries can embed uncompressed, malformed, or excessively large assets (e.g., a 196 MiB raw icon bitmap or a "decompression bomb" graphic). Attempting to render such assets directly into memory or UI canvases triggers immediate Android Dalvik/ART `OutOfMemoryError` crashes or Skia native heap exhaustion.

**WHEN TO APPLY**:
Any package installer, file manager, system browser, or review list that inspects external or installed application binaries and renders their embedded graphic assets.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
fun decodeAppIconSafely(
    iconStreamProvider: () -> InputStream,
    maxAllowedWidthPx: Int = 192,
    maxAllowedHeightPx: Int = 192,
    maxByteSize: Long = 10 * 1024 * 1024 // 10MB byte cap
): Bitmap? {
    // 1. Guard against unbounded asset streams
    val rawBytes = iconStreamProvider().use { input ->
        val buffer = ByteArrayOutputStream()
        val data = ByteArray(8192)
        var totalBytesRead = 0L
        var bytesRead: Int
        while (input.read(data).also { bytesRead = it } != -1) {
            totalBytesRead += bytesRead
            if (totalBytesRead > maxByteSize) {
                return null // Guard: Exceeded raw stream safety cap
            }
            buffer.write(data, 0, bytesRead)
        }
        buffer.toByteArray()
    }

    // 2. Query dimensions without memory allocation
    val options = BitmapFactory.Options().apply {
        inJustDecodeBounds = true
    }
    BitmapFactory.decodeByteArray(rawBytes, 0, rawBytes.size, options)

    if (options.outWidth <= 0 || options.outHeight <= 0) return null

    // 3. Compute power-of-two subsampling factor
    var inSampleSize = 1
    while ((options.outWidth / inSampleSize) > maxAllowedWidthPx ||
           (options.outHeight / inSampleSize) > maxAllowedHeightPx) {
        inSampleSize *= 2
    }

    // 4. Decode subsampled bitmap into constrained heap allocation
    val decodeOptions = BitmapFactory.Options().apply {
        this.inSampleSize = inSampleSize
        inPreferredConfig = Bitmap.Config.ARGB_8888
    }

    return BitmapFactory.decodeByteArray(rawBytes, 0, rawBytes.size, decodeOptions)
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct stream decode into Bitmap without dimension query or bounds
fun decodeAppIconUnsafe(packageContext: Context, appInfo: ApplicationInfo): Drawable {
    // VIOLATION: If an external app ships an uncompressed 196 MiB launcher icon,
    // loadIcon loads the entire uncompressed bitmap into the main UI thread's memory space,
    // resulting in an immediate OutOfMemoryError and crash.
    return appInfo.loadIcon(packageContext.packageManager)
}
```

**VERIFICATION METHOD**:
Write a JVM/Android unit test injecting an APK containing a test image of dimension 8192x8192 (196 MiB uncompressed raw RGBA). Run `decodeAppIconSafely` with `maxAllowedWidthPx = 192`. Assert that:
1. The allocated Bitmap dimensions do not exceed 256x256.
2. The heap usage increase during decoding is under 2 MB.
3. No `OutOfMemoryError` is thrown.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:34:03.203Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496443203",
    "title": "Bounded Graphic Asset Allocation with Target-Density Subsampling for Untrusted Manifests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store/komi-store",
    "source_uri": "https://github.com/komi-store/komi-store",
    "source_version": "HEAD",
    "content_hash": "66edee7c966f7000fa77116d456b026af71cd9591fe7bd950db6d60839d278af"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:34:03.203Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d4d0e21260a4502a52e0680643845ca1610977d8d472d537b964cd2cb0eb4353"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
