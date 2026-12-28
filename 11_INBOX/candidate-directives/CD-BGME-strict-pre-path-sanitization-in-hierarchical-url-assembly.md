# Candidate Directive: [CD-BGME] Strict Pre-Path Sanitization in Hierarchical URL Assembly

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
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When dynamically concatenating path segments to a base URL, the system MUST NOT concatenate before parsing and stripping existing query strings (`?`) or fragment identifiers (`#`). Path additions MUST be injected immediately following the URL path component and strictly preceding any query or fragment delimiter. If the base URL contains a fragment or query, it MUST be parsed and reconstituted per RFC 3986, or rejected outright.

**WHY**:
Blind string concatenation (e.g., `$baseUrl . '/' . $subPath`) when `$baseUrl` already has a query or fragment generates invalid, unresolvable paths (e.g., `https://example.com/?query=1/subpath` or `https://example.com/#section/subpath`). Crawlers parse the subpath as part of the query parameter value or client fragment, silently dropping intended canonical paths.

**WHEN TO APPLY**:
URL builder engines, canonical resolvers, dynamic sitemap item generators, and link generation services.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Http;

use InvalidArgumentException;

final class CanonicalUrlBuilder
{
    public static function appendPath(string $baseUrl, string $subPath): string
    {
        $parts = parse_url($baseUrl);
        if ($parts === false || !isset($parts['scheme'], $parts['host'])) {
            throw new InvalidArgumentException("Malformed base URL: {$baseUrl}");
        }

        $existingPath = rtrim($parts['path'] ?? '', '/');
        $cleanSubPath = ltrim($subPath, '/');
        
        $newPath = $existingPath . '/' . $cleanSubPath;
        if (!str_starts_with($newPath, '/')) {
            $newPath = '/' . $newPath;
        }

        $authority = $parts['scheme'] . '://' . $parts['host'];
        if (isset($parts['port'])) {
            $authority .= ':' . $parts['port'];
        }

        $reconstituted = $authority . $newPath;
        if (isset($parts['query'])) {
            $reconstituted .= '?' . $parts['query'];
        }
        if (isset($parts['fragment'])) {
            $reconstituted .= '#' . $parts['fragment'];
        }

        return $reconstituted;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Naive string concatenation leads to corrupt query/fragment positions
function buildCanonical(string $base, string $slug): string {
    // If $base is "https://example.com?category=shoes", this produces:
    // "https://example.com?category=shoes/running-shoe-1"
    return rtrim($base, '/') . '/' . ltrim($slug, '/');
}
```

**VERIFICATION METHOD**:
```php
public function testPathAppendedBeforeQueryAndFragment(): void
{
    $base = 'https://example.com/shop?sort=desc#top';
    $result = CanonicalUrlBuilder::appendPath($base, 'product-1');
    self::assertSame('https://example.com/shop/product-1?sort=desc#top', $result);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:06.758Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449366758",
    "title": "Strict Pre-Path Sanitization in Hierarchical URL Assembly",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Maatify/php-seo",
    "source_uri": "https://github.com/Maatify/seo",
    "source_version": "HEAD",
    "content_hash": "324576c1aebe9bf3a0297aa35b6f58fc9351855ffd284f819ffc7c23832b0cb6"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:06.758Z"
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
  "auth_token": "14163859d6a6edcf0bdc1c326f5a29861fd674d39c64e8fc227cab3db62885d3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
