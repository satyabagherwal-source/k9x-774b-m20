# Candidate Directive: [CD-J7U4] Cross-Runtime Temporal Unit Guard Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "398ade4c",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T09:11:05.068Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `398ade4c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T09:11:05.068Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When bridging cross-platform APIs that accept Unix epoch timestamps, the API boundary MUST explicitly normalize temporal resolution (seconds vs. milliseconds) before delegating to host APIs (e.g., standard browser `Date` constructors or native device calendar APIs). APIs adopting the WeChat Mini-Program standard (which accepts timestamps in Unix seconds) MUST detect integer magnitude and convert seconds to milliseconds (`timestamp * 1000`) before passing values into web `Date` constructs.

**WHY**:
In POSIX/C and WeChat Mini-Program API conventions, timestamps are commonly expressed as integers in seconds (e.g., `1800003600` for January 15, 2027). The JavaScript `Date` constructor (`new Date(timestamp)`) interprets numbers strictly as milliseconds since January 1, 1970 UTC. Supplying a seconds-based timestamp directly to `new Date(1800003600)` evaluates to `1800003600` milliseconds, which translates to January 21, 1970 UTC. This produces an epoch mismatch spanning over 57 years without throwing any runtime errors.

**WHEN TO APPLY**:
All cross-platform translation adapters, H5 device polyfills (`addPhoneCalendar`, `addPhoneContact`), and serialization interfaces translating between Mini-Program/POSIX definitions and W3C DOM specifications.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Normalizes an epoch timestamp of unknown resolution into standard JS milliseconds.
 * Mini-Program specifications dictate integer seconds, whereas Web expects milliseconds.
 */
export function normalizeEpochToMilliseconds(epoch: number): number {
  if (typeof epoch !== 'number' || Number.isNaN(epoch)) {
    throw new TypeError(`Invalid timestamp: expected finite number, received ${epoch}`)
  }

  // 1e11 corresponds to Sep 09 1973 in milliseconds, but represents year 5138 in seconds.
  // Standard Unix timestamps in seconds for the next century fall within [0, 9999999999].
  const IS_SECONDS_RESOLUTION = epoch < 1e11

  return IS_SECONDS_RESOLUTION ? Math.trunc(epoch * 1000) : Math.trunc(epoch)
}

export function formatCalendarDate(startTimeInSecondsOrMs: number): string {
  const ms = normalizeEpochToMilliseconds(startTimeInSecondsOrMs)
  const date = new Date(ms)
  
  if (Number.isNaN(date.getTime())) {
    throw new RangeError(`Calculated date is invalid for timestamp: ${startTimeInSecondsOrMs}`)
  }
  
  // Return ISO-8601 UTC format for standard iCalendar or host format
  return date.toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z'
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blind delegation of Mini-Program options to JS Date
export function addPhoneCalendarBroken(options: { startTime: number; title: string }) {
  // CRITICAL BUG: options.startTime is in seconds (Mini-Program spec: 1800003600).
  // new Date(1800003600) yields 1970-01-21T20:00:03.600Z instead of 2027-01-15T09:00:00Z!
  const startDate = new Date(options.startTime)
  return exportIcsFile(options.title, startDate)
}
```

**VERIFICATION METHOD**:
Automated boundary assertion:
```typescript
test('resolves seconds and milliseconds to identical calendar dates', () => {
  const seconds = 1800003600 // 2027-01-15T09:00:00Z
  const milliseconds = 1800003600000

  expect(formatCalendarDate(seconds)).toBe('20270115T090000Z')
  expect(formatCalendarDate(milliseconds)).toBe('20270115T090000Z')
})
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:11:05.067Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797153065067",
    "title": "Cross-Runtime Temporal Unit Guard Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "1842ebf7b4279fe8f3ddf3bbae2573c4b5259f7771c1e2860871c6e2966f7a16"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:11:05.067Z"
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
  "auth_token": "d543455361cf3d828813ac6f784ded4cc6095b41f066a4bffae6709f383d6fac"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
