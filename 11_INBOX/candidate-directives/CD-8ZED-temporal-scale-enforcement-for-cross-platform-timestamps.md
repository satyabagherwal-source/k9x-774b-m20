# Candidate Directive: [CD-8ZED] Temporal Scale Enforcement for Cross-Platform Timestamps

<!-- PROVENANCE_START
{
  "source_repository": "nervjs-taro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:29:24.503Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nervjs-taro-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nervjs-taro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:29:24.503Z`  
> **Learning ID**: `LEARN-EVO-nervjs-taro-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an interface specifies a Unix timestamp contract across heterogeneous platforms (Mini Program vs. Browser vs. Native), time-unit parsing MUST explicitly normalize the input scale by multiplying seconds by `1,000` or dividing milliseconds by `1,000` prior to passing into native `Date` constructors. Code MUST NOT pass arbitrary timestamp numbers directly into `new Date(value)` without asserting scale unit invariants.

**WHY**:
JavaScript's `new Date(number)` constructor universally expects millisecond resolution (epoch offset in milliseconds). Public cross-platform API specifications often standardize on Unix timestamps in seconds (10 digits, e.g., `1800003600` for the year 2027). Passing a second-scale timestamp directly into `new Date(1800003600)` evaluates to `1800003600 ms` (approx. 20.8 days after January 1, 1970). The date silently corrupts to January 21/22, 1970, without throwing a runtime error.

**WHEN TO APPLY**:
Apply in all platform adaptation layers, serialization protocols, calendar integrations, and API gateways where timestamps arrive as raw numbers or numeric strings from cross-platform configurations.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Normalizes input time into a valid Date object.
 * Asserts second vs millisecond resolution based on explicit contract:
 * Input contract: Unix timestamp in seconds (number | string).
 */
export function parseUnixTime(timeInSeconds: number | string): Date {
  const numericTime = Number(timeInSeconds);
  if (!Number.isFinite(numericTime)) {
    throw new TypeError(`Invalid timestamp: expected finite number, received "${timeInSeconds}"`);
  }
  // Enforce milliseconds conversion from seconds specification
  return new Date(numericTime * 1000);
}

// Default generation pattern MUST adhere to the same scale unit
export function getSystemTimestampSeconds(): number {
  return Math.floor(Date.now() / 1000);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct initialization treats seconds as milliseconds.
// Yields 1970-01-21T20:00:03.600Z instead of 2027-01-15T09:00:00.000Z.
const startTime = 1800003600;
const start = new Date(startTime); // BUG: Corrupted by factor of 1000!

// ANTI-PATTERN: Default fallback unit mismatch
const { startTime = new Date().getTime() } = options; // BUG: Default is ms, user input is sec!
const start = new Date(startTime * 1000); // Now default is corrupted (2027 becomes year 53000+)
```

**VERIFICATION METHOD**:
Enforce dual unit testing validating both timestamp bounds:
```typescript
test('parseUnixTime correctly resolves 2027 second-scale timestamps', () => {
  const secondTimestamp = 1800003600;
  const parsed = parseUnixTime(secondTimestamp);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:29:24.659Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552964659",
    "title": "Temporal Scale Enforcement for Cross-Platform Timestamps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nervjs-taro-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4adf50d249d3a76e5a3a292534d8b3901c4ad9422a2d911dff83423387f81a0a"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:29:24.659Z"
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
  "auth_token": "efc7124ce56faf1ee2fe5fd39ab278ad58a8f39924e07d3f9aa4512bbb7c63d6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
