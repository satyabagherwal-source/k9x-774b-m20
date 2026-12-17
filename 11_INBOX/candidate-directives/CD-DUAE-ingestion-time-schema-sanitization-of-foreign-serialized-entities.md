# Candidate Directive: [CD-DUAE] Ingestion-Time Schema Sanitization of Foreign Serialized Entities

<!-- PROVENANCE_START
{
  "source_repository": "amir1376/ab-download-manager",
  "source_url": "https://github.com/amir1376/ab-download-manager",
  "source_version": "7d7c9362",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:09:34.358Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-amir1376-ab-download-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376/ab-download-manager](https://github.com/amir1376/ab-download-manager) (Revision: `7d7c9362`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:09:34.358Z`  
> **Learning ID**: `learn-github-amir1376-ab-download-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    for (corrupt in corruptRecords) {
        val result = runCatching {
            val item = FakeDownloadItem(fileChecksum = corrupt)
            component.getChecksumAlgorithmForItem(item)
        }
        assertTrue(result.isSuccess)
        assertEquals(FileChecksumAlgorithm.default().algorithm, result.getOrNull())
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:34.356Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502174356",
    "title": "Ingestion-Time Schema Sanitization of Foreign Serialized Entities",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376/ab-download-manager",
    "source_uri": "https://github.com/amir1376/ab-download-manager",
    "source_version": "HEAD",
    "content_hash": "7b2e7e14188468b0a3e3d976012f839851bbe944e2b42a487922b334b72f938e"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:34.356Z"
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
  "auth_token": "b3e9107d7c66bdceb20a9732c74f2f296cee628767e73e7a40cf760555b5d63d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
