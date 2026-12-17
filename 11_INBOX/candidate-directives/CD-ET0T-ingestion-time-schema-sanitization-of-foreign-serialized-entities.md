# Candidate Directive: [CD-ET0T] Ingestion-Time Schema Sanitization of Foreign Serialized Entities

<!-- PROVENANCE_START
{
  "source_repository": "amir1376-ab-download-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:10:19.197Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-amir1376-ab-download-manager-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376-ab-download-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:10:19.197Z`  
> **Learning ID**: `LEARN-EVO-amir1376-ab-download-manager-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When deserializing or hydrating domain models from untrusted persistence stores, cross-process IPC, or local storage layers, the parser MUST wrap domain factory conversions in defensive containment blocks (e.g., `runCatching` returning null/fallback) and MUST NOT assume that persisted string keys conform to current enumeration or grammar invariants.

**WHY**:
Schema drift, legacy migration omissions, manual user edits to disk-backed databases, or third-party extension payloads can inject malformed or unsupported tokens into string fields (such as algorithm identifiers or hash representations). Direct invocation of parsing factories (e.g., `FileChecksum.fromString(raw)`) without structural containment causes unhandled runtime exceptions (`IllegalArgumentException`, `IllegalStateException`) during UI state initialization, crashing entire list views and navigation nodes.

**WHEN TO APPLY**:
Apply to all deserialization entry points, database entity mappings to UI models, and foreign data transitions in Kotlin, TypeScript, Rust, Go, or Java—specifically when reading from SQLite, JSON files, local state key-value stores, or web IPC channels.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// In BaseFileChecksumComponent.kt
fun getChecksumAlgorithmForItem(downloadItem: IDownloadItem): String {
    // Defensively parse foreign/persisted inputs. Fall back to component default if parse fails.
    return runCatching {
        FileChecksum.fromNullableString(downloadItem.fileChecksum)
    }.getOrNull()?.algorithm ?: selectedDefaultAlgorithm.value.algorithm
}

// In Domain Model Factory
object FileChecksum {
    fun fromNullableString(raw: String?): FileChecksum? {
        if (raw.isNullOrBlank()) return null
        val parts = raw.split(":")
        require(parts.size == 2) { "Malformed checksum string: $raw" }
        val algo = SupportedAlgorithms.fromStringOrNull(parts[0]) 
            ?: throw IllegalArgumentException("Unsupported algorithm: ${parts[0]}")
        return FileChecksum(algo, parts[1])
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct dereference assuming persistence matches current code constraints
fun getChecksumAlgorithmForItem(downloadItem: IDownloadItem): String {
    // Crashes application if downloadItem.fileChecksum is corrupt, renamed, or obsolete
    return downloadItem.fileChecksum?.let {
        FileChecksum.fromString(it).algorithm 
    } ?: selectedDefaultAlgorithm.value.algorithm
}
```

**VERIFICATION METHOD**:
Enforce compliance with property-based unit tests asserting that arbitrary random garbage strings injected into persisted storage fields evaluate to the designated default state without raising exceptions:
```kotlin
@Test
fun `verify malformed checksum inputs fall back cleanly without throwing`() {
    val corruptRecords = listOf("::", "MD5", "UNKNOWN_ALGO:12345", " ", "\n\r", "SHA256:")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:10:19.371Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502219371",
    "title": "Ingestion-Time Schema Sanitization of Foreign Serialized Entities",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376-ab-download-manager-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e85e8cb80dc3b81e977826f014b809a343de3ddff8c9bfe02ee39019057249b9"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:10:19.372Z"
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
  "auth_token": "50cdf32e0eb97c7eaf4b1871df9fff5b56bc443b8a12952d891c947edbbe7446"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
