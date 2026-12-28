# Candidate Directive: [CD-BGMD] Zero-Width Control Boundary Stripping on Inbound URLs

<!-- PROVENANCE_START
{
  "source_repository": "Maatify/php-seo",
  "source_url": "https://github.com/Maatify/seo",
  "source_version": "8415bd0e",
  "license": "MIT",
  "timestamp": "2026-12-28T09:16:06.758Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maatify-php-seo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Maatify/php-seo](https://github.com/Maatify/seo) (Revision: `8415bd0e`).  
> **License**: MIT | **Timestamp**: `2026-12-28T09:16:06.758Z`  
> **Learning ID**: `learn-github-maatify-php-seo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When normalizing, canonicalizing, or validating inbound URLs for search engines, web crawlers, or sitemaps, the system MUST NOT rely solely on standard ASCII whitespace trimming (`trim()`). The system MUST strip invisible Unicode formatting codepoints: Zero-Width Space (`U+200B`), Word Joiner (`U+2060`), Byte Order Mark (`U+FEFF`), and Unicode Separator category codepoints (`\p{Z}` / `\x{85}`), combined with the PCRE end-of-subject anchor (`\z` or `$D`).

**WHY**:
CMS content, copy-pasted URLs, and automated syndication pipelines frequently inject zero-width formatting characters (ZWSP, BOM) from rich-text editors or UTF-8 BOM headers. Standard `trim()` leaves these intact. When rendered into canonical headers, XML sitemaps, or hreflang tags, search crawlers (Googlebot, Bingbot) treat `https://example.com/\u200Bpath` as a distinct 404 URL or throw malformed URL errors, causing canonical fragmentation and indexation failure.

**WHEN TO APPLY**:
Every URL entry point in SEO builders, XML sitemaps, canonical link generation, hreflang mappings, redirect managers, and crawler user-agent definitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Normalization;

final class UrlSanitizer
{
    /**
     * Strips leading/trailing ASCII whitespace, Unicode spaces (\p{Z}),
     * Next Line (\x{85}), Zero-Width Space (U+200B), Word Joiner (U+2060),
     * and Byte Order Mark (U+FEFF).
     */
    public static function sanitizeUrl(string $url): string
    {
        $trimmed = trim($url);
        if ($trimmed === '') {
            return '';
        }

        // Use \A and \z for absolute boundary assertions.
        // The 'u' flag enables strict UTF-8 mode.
        $sanitized = preg_replace(
            '~^[\s\x{85}\p{Z}\x{200B}\x{2060}\x{FEFF}]+|[\s\x{85}\p{Z}\x{200B}\x{2060}\x{FEFF}]+$~uD',
            '',
            $trimmed
        );

        return $sanitized ?? $trimmed;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Standard trim() does not catch invisible Unicode characters
function setCanonical(string $url): void {
    // FAILS: "https://example.com/\u{FEFF}" passes unchanged, breaking downstream crawlers
    $this->canonical = trim($url); 
}
```

**VERIFICATION METHOD**:
Run an automated test verifying that URLs surrounded by `\u{200B}`, `\u{2060}`, `\u{FEFF}`, and `\u{00A0}` normalize to the exact raw ASCII URI:
```php
public function testSanitizerRemovesInvisibleUnicode(): void
{
    $dirtyUrl = "\xEF\xBB\xBFhttps://example.com/item\xE2\x80\x8B"; // BOM + URL + ZWSP
    self::assertSame('https://example.com/item', UrlSanitizer::sanitizeUrl($dirtyUrl));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:06.755Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449366755",
    "title": "Zero-Width Control Boundary Stripping on Inbound URLs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Maatify/php-seo",
    "source_uri": "https://github.com/Maatify/seo",
    "source_version": "HEAD",
    "content_hash": "fce225a726b852beb3cde19b67e1e667b1376931f85c9e1e3538c8b1e786a518"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:06.755Z"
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
  "auth_token": "b73c8000183ec01dd5e2348ccfc72d26806995f0108a5dfdbef3e12926935fa7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
