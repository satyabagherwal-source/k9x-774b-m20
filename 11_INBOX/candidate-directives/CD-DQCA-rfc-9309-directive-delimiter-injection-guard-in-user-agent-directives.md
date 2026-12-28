# Candidate Directive: [CD-DQCA] RFC 9309 Directive Delimiter Injection Guard in User-Agent Directives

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
    "title": "RFC 9309 Directive Delimiter Injection Guard in User-Agent Directives",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maatify-seo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4ce2a2b7bc5bc3b570744509140d79839bce460b7d969e22d36fb82f06759bcc"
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
  "auth_token": "5d422cea26dc434598fdb8a40e6f095e4450ae2c7ce284a190aad17ee00a03eb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
