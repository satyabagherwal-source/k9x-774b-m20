# Candidate Directive: [CD-670I] Temporal Scale Enforcement for Cross-Platform Timestamps

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "6b097905",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T10:27:14.562Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `6b097905`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T10:27:14.562Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  expect(parsed.getUTCFullYear()).toBe(2027);
  expect(parsed.getUTCMonth()).toBe(0); // January
  expect(parsed.getUTCDate()).toBe(15);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:27:14.560Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552834560",
    "title": "Temporal Scale Enforcement for Cross-Platform Timestamps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "0d2cfff53b5d619bc82a918bc4c3cf3d44950ad86a217546acd9db574ac71936"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:27:14.560Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e340c8f84c0cd8b80f1c423e39fbc2142a33482db16d605d8f76264eda92470e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
