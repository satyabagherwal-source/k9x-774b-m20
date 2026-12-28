# Candidate Directive: [CD-BGMF] RFC 9309 Directive Delimiter Injection Guard in User-Agent Directives

<!-- PROVENANCE_START
{
  "source_repository": "Maatify/php-seo",
  "source_url": "https://github.com/Maatify/seo",
  "source_version": "8415bd0e",
  "license": "MIT",
  "timestamp": "2026-12-28T09:16:06.759Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maatify-php-seo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Maatify/php-seo](https://github.com/Maatify/seo) (Revision: `8415bd0e`).  
> **License**: MIT | **Timestamp**: `2026-12-28T09:16:06.759Z`  
> **Learning ID**: `learn-github-maatify-php-seo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
Any user-agent string used in generating or validating `robots.txt` MUST NOT contain the comment token `#` or newline characters (`\r`, `\n`). The field MUST be strictly validated before serialization.

**WHY**:
In RFC 9309 (Robots Exclusion Protocol), the `#` character demarcates inline comments. Everything following `#` on that line is discarded by compliant crawlers. Supplying `Good#Bot` as a user agent produces `User-agent: Good#Bot`, which crawlers interpret as `User-agent: Good`. Supplying `#` alone outputs an empty user agent directive, breaking rule grouping and inadvertently applying subsequent disallow rules to all robots or invalidating the block entirely.

**WHEN TO APPLY**:
Robots exclusion generation routines, dynamic crawler rule managers, and robots DTO builders.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Robots;

use InvalidArgumentException;

final class RobotsRuleDTO
{
    public readonly string $userAgent;

    public function __construct(string $userAgent)
    {
        $sanitized = trim($userAgent);
        
        if ($sanitized === '') {
            throw new InvalidArgumentException('User-Agent cannot be empty.');
        }

        // RFC 9309 Section 2.2.1: Disallow comments (#) and CRLF line breaks
        if (preg_match('/[#\r\n]/', $sanitized) === 1) {
            throw new InvalidArgumentException(
                "Invalid User-Agent '{$userAgent}': Contains comment token (#) or line break."
            );
        }

        $this->userAgent = $sanitized;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Rendering raw User-Agent allows comment truncation and policy bypass
function renderRule(string $ua, array $disallow): string {
    // If $ua is "Googlebot # internal crawler", output is:
    // "User-agent: Googlebot # internal crawler" (interprets as Googlebot!)
    // If $ua is "#", output is "User-agent: #" (syntax failure)
    return "User-agent: {$ua}\n" . implode("\n", array_map(fn($p) => "Disallow: {$p}", $disallow));
}
```

**VERIFICATION METHOD**:
Assert an exception is raised when generating directives containing comment characters:
```php
public function testRejectsCommentDelimiterInUserAgent(): void
{
    $this->expectException(InvalidArgumentException::class);
    new RobotsRuleDTO('Bad#Bot');
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:06.759Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449366759",
    "title": "RFC 9309 Directive Delimiter Injection Guard in User-Agent Directives",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Maatify/php-seo",
    "source_uri": "https://github.com/Maatify/seo",
    "source_version": "HEAD",
    "content_hash": "5aff67510ef2da94cb8fd10e0858a855b7bdeb157953c54b7584740c303153fd"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:06.759Z"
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
  "auth_token": "8c21ec278e5cb9a99cfd7d85184e529856a7a578e76404925617b0f53e9bed76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
