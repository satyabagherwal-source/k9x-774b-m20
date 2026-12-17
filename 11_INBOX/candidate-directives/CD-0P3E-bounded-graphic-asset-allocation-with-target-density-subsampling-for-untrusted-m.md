# Candidate Directive: [CD-0P3E] Bounded Graphic Asset Allocation with Target-Density Subsampling for Untrusted Manifests

<!-- PROVENANCE_START
{
  "source_repository": "komi-store-komi-store-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:35:22.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-komi-store-komi-store-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store-komi-store-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:35:22.043Z`  
> **Learning ID**: `LEARN-EVO-komi-store-komi-store-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:35:22.249Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496522249",
    "title": "Bounded Graphic Asset Allocation with Target-Density Subsampling for Untrusted Manifests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store-komi-store-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d7190ec130c160b69e85becfd5d0f34fa479070ea6796db138bcbaae1a27fcbc"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-17T08:35:22.249Z"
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
  "auth_token": "5a12144a325382307406de568d55c65c24b5cd6055cbc1d839e8e9e91a283962"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
