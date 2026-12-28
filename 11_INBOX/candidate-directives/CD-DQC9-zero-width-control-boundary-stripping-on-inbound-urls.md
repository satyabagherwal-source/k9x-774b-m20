# Candidate Directive: [CD-DQC9] Zero-Width Control Boundary Stripping on Inbound URLs

<!-- PROVENANCE_START
{
  "source_repository": "maatify-seo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:17:52.439Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maatify-seo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maatify-seo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:17:52.439Z`  
> **Learning ID**: `LEARN-EVO-maatify-seo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:17:52.663Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449472663",
    "title": "Zero-Width Control Boundary Stripping on Inbound URLs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maatify-seo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b4724496fa0e32223457d237f00337942ac10faa32b79f86b0923fc8ea1e2248"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:17:52.663Z"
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
  "auth_token": "771ffda9a206b61754b86a7670c32fe98b03d2e56c385aea38fc494402d04f74"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
