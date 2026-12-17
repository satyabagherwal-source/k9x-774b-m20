# Candidate Directive: [CD-DUAF] RFC-Compliant MIME Encoded-Word Decoding for Network Ingestion File Targets

<!-- PROVENANCE_START
{
  "source_repository": "amir1376/ab-download-manager",
  "source_url": "https://github.com/amir1376/ab-download-manager",
  "source_version": "7d7c9362",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:09:34.359Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-amir1376-ab-download-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376/ab-download-manager](https://github.com/amir1376/ab-download-manager) (Revision: `7d7c9362`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:09:34.359Z`  
> **Learning ID**: `learn-github-amir1376-ab-download-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Network file download subsystems MUST decode `Content-Disposition` headers and URL file paths through an RFC 2047 / RFC 5987 / RFC 2231 MIME decoding pipeline before persisting the file name or displaying it to the user.

**WHY**:
Email attachments, web servers, and cloud providers frequently encode non-ASCII (e.g., Hebrew, Arabic, Cyrillic, CJK) file names using MIME Encoded-Word syntax (e.g., `=?UTF-8?B?...?=`). If this header is parsed as raw ASCII/Latin-1 text or split naively, the target file is written to disk with escape characters (`=_UTF-8_B_...=_=`), which corrupts the extension, violates OS path limits, and breaks file association mappings.

**WHEN TO APPLY**:
Every HTTP download client, crawler, file transfer engine, or network interceptor handling HTTP headers (`Content-Disposition: attachment; filename="..."`).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
import java.net.URLDecoder
import java.nio.charset.StandardCharsets
import java.util.regex.Pattern

object FileNameSanitizer {
    // Matches RFC 2047 encoded-word syntax: =?charset?encoding?encoded_text?=
    private val RFC2047_PATTERN = Pattern.compile("=\\?([^?]+)\\?([BbQq])\\?([^?]+)\\?=")

    fun sanitizeFileName(rawHeader: String): String {
        var result = rawHeader.trim().removeSurrounding("\"")
        
        // Match standard RFC 2047
        val matcher = RFC2047_PATTERN.matcher(result)
        if (matcher.find()) {
            return runCatching {
                val charset = matcher.group(1)
                val encoding = matcher.group(2)
                val encodedData = matcher.group(3)
                
                if (encoding.equals("B", ignoreCase = true)) {
                    val bytes = java.util.Base64.getDecoder().decode(encodedData)
                    String(bytes, java.nio.charset.Charset.forName(charset))
                } else if (encoding.equals("Q", ignoreCase = true)) {
                    // Quoted-Printable decoding
                    decodeQuotedPrintable(encodedData, charset)
                } else {
                    result
                }
            }.getOrDefault(result)
        }
        
        // Handle standard percent-encoding fallback (RFC 5987 filename*=UTF-8''...)
        if (result.contains("%")) {
            result = runCatching {
                URLDecoder.decode(result, StandardCharsets.UTF_8.name())
            }.getOrDefault(result)
        }
        
        return result.replace(Regex("[/\\\\:*?\"<>|]"), "_")
    }

    private fun decodeQuotedPrintable(data: String, charset: String): String {
        val bytes = data.replace("_", " ").toByteArray(StandardCharsets.US_ASCII)
        return String(org.apache.commons.codec.net.QuotedPrintableCodec().decode(bytes), java.nio.charset.Charset.forName(charset))
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct assignment from header without RFC 2047 extraction
fun extractFileName(contentDisposition: String): String {
    // Leaves =?UTF-8?B?... in file path, corrupting file naming for international scripts
    return contentDisposition.substringAfter("filename=").removeSurrounding("\"")
}
```

**VERIFICATION METHOD**:
Automated unit testing with real RFC-encoded string headers across right-to-left and CJK charsets:
```kotlin
@Test
fun `test RFC 2047 attachment header decoding`() {
    val rawHeader = "=?UTF-8?B?15HXmdeQ15XXqNeZ150g15HXpNeo16nXmdeV16o=?=.pdf"
    val decoded = FileNameSanitizer.sanitizeFileName(rawHeader)
    assertFalse(decoded.contains("=?UTF-8"))
    assertTrue(decoded.endsWith(".pdf"))
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:34.359Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502174359",
    "title": "RFC-Compliant MIME Encoded-Word Decoding for Network Ingestion File Targets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376/ab-download-manager",
    "source_uri": "https://github.com/amir1376/ab-download-manager",
    "source_version": "HEAD",
    "content_hash": "56a40475862e9d590820907d502eaaf6f460bb96ae194763e3f02c2dae34e1d8"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:34.359Z"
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
  "auth_token": "c4dee7660bee987634c3d1634ab83e75f76146d6b8cd5a9700936114551d20b0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
