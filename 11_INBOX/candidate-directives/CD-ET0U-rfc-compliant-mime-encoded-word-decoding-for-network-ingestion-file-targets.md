# Candidate Directive: [CD-ET0U] RFC-Compliant MIME Encoded-Word Decoding for Network Ingestion File Targets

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:10:19.373Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502219373",
    "title": "RFC-Compliant MIME Encoded-Word Decoding for Network Ingestion File Targets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376-ab-download-manager-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e9159bcd4fc155b6d408ff9428a824ed57ad3e0722d409bae0821ee56dd19b4a"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:10:19.373Z"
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
  "auth_token": "397873caac814bd0cc3fcde6389fce38cc21ba099b0d20ef291414612ef73a83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
