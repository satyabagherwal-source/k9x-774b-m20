# Candidate Directive: [CD-8ZED] Explicit Value Checking for Zero-Allowed Dimensional Descriptors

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:29:24.661Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552964661",
    "title": "Explicit Value Checking for Zero-Allowed Dimensional Descriptors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nervjs-taro-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a60ed32c60d61816ebe7ad7deda4cef275fbb1007b13b39b14014b5edb3810fd"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:29:24.661Z"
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
  "auth_token": "81c03b22800f70bde9bdb39f42d987eb8d443b4a3516fa3e88d9c0966ddf7b36"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
