# Candidate Directive: [CD-670J] Explicit Value Checking for Zero-Allowed Dimensional Descriptors

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "6b097905",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T10:27:14.563Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `6b097905`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T10:27:14.563Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When building query strings, media descriptors, style dimensions, or layout bounds from configuration dictionaries, you MUST NEVER check value presence using truthy evaluation (`if (val)` or `val || default`) if `0` is a valid domain value. You MUST explicitly check for undefined or null (`val !== undefined && val !== null`).

**WHY**:
In CSS media queries (e.g., `(max-width: 0px)`), layout engines, and coordinate systems, `0` is a distinct structural constraint representing zero boundary (e.g., matching a collapsed container). Truthy checks evaluate `0` to `false`, discarding the condition entirely. This yields an invalid empty query string (e.g., generating empty media query lists), causing conditional logic or listener triggers to fail silently.

**WHEN TO APPLY**:
Apply in all styling compilers, media query transformers, canvas/SVG bounding box calculations, and dimension parsers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface DimensionDescriptor {
  minWidth?: number;
  maxWidth?: number;
  minHeight?: number;
  maxHeight?: number;
}

export function buildMediaQueryString(descriptor: DimensionDescriptor): string {
  const conditions: string[] = [];
  
  // Safe: Explicit null/undefined checks preserve zero
  if (typeof descriptor.minWidth === 'number' && Number.isFinite(descriptor.minWidth)) {
    conditions.push(`(min-width: ${descriptor.minWidth}px)`);
  }
  if (typeof descriptor.maxWidth === 'number' && Number.isFinite(descriptor.maxWidth)) {
    conditions.push(`(max-width: ${descriptor.maxWidth}px)`);
  }
  
  return conditions.join(' and ');
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: maxWidth: 0 is falsy, silently dropping the constraint!
function buildBadMediaQuery(descriptor: DimensionDescriptor): string {
  const conditions: string[] = [];
  if (descriptor.maxWidth) { // Fails when maxWidth === 0
    conditions.push(`(max-width: ${descriptor.maxWidth}px)`);
  }
  return conditions.join(' and '); // Returns "" instead of "(max-width: 0px)"
}
```

**VERIFICATION METHOD**:
Implement a property-based test targeting edge-case zero coordinates:
```typescript
test('buildMediaQueryString preserves 0px constraints', () => {
  const result = buildMediaQueryString({ maxWidth: 0 });
  expect(result).toBe('(max-width: 0px)');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:27:14.562Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552834562",
    "title": "Explicit Value Checking for Zero-Allowed Dimensional Descriptors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "5d14b8712b33b3ea05d9fc6a005f13a8c0f13262fd1e6aee5d1f72d8012fc49f"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:27:14.562Z"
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
  "auth_token": "40ccd24b977a2bc25d9fdcbc4274b23774f061698611bc0b62a9c3b41e649d39"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
