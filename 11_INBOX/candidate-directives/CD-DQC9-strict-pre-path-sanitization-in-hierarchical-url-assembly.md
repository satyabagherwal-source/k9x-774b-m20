# Candidate Directive: [CD-DQC9] Strict Pre-Path Sanitization in Hierarchical URL Assembly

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:17:52.665Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449472665",
    "title": "Strict Pre-Path Sanitization in Hierarchical URL Assembly",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maatify-seo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c91bfa25adcf3b49e19e388928d78c509705c12df6e2a6afb825d5c13ea4c57f"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:17:52.665Z"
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
  "auth_token": "a36f9a8b68405f8d2fc6f788cff496191501ba1e4e6fbceec21684bef8600287"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
