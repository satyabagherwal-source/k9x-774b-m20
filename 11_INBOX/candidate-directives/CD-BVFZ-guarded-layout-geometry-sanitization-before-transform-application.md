# Candidate Directive: [CD-BVFZ] Guarded Layout Geometry Sanitization Before Transform Application

<!-- PROVENANCE_START
{
  "source_repository": "czy0729-bangumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T09:35:26.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-czy0729-bangumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [czy0729-bangumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T09:35:26.225Z`  
> **Learning ID**: `LEARN-EVO-czy0729-bangumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
Components calculating physical layout measurements (via `onLayout`, `Measure`, or `ResizeObserver`) MUST sanitize dimensions through an explicit finite-value validator (`Number.isFinite`) and enforce a geometric lower-bound clamping (`Math.max(val, MIN_BOUND)`) BEFORE dispatching the value into animation interpolation drivers (`withTiming`, `withSpring`, or CSS transform vectors). Non-finite values (`NaN`, `Infinity`, `undefined`) MUST fallback to predefined deterministic dimensional constants.

**WHY**:
During flexbox re-calculation, container unmounting, or initial rendering on native Android/iOS, layout measurement events can emit `0`, negative numbers, or `NaN` (especially under edge cases involving uncalculated percentages or font-metrics calculation). Passing `NaN` or unvalidated negative dimensions directly into native translation drivers (e.g., `translateY: withTiming(target)`) causes native crash dumps (`IllegalArgumentException` in Android Yoga layout engine, or SIGSEGV in iOS CoreAnimation due to non-finite matrix transforms).

**WHEN TO APPLY**:
Any UI component that dynamically measures its content height or width (e.g., Accordions, Bottom Sheets, Popovers, Collapsible Headers, Virtualized Stacks) and maps the measured size to transform translations or clip paths.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Extracted from src/components/accordion/utils.ts and action-sheet/utils.ts
export const MIN_ACCORDION_HEIGHT = 1

export function getMeasuredHeight(rawHeight: number, minHeight = MIN_ACCORDION_HEIGHT): number {
  return Number.isFinite(rawHeight) ? Math.max(rawHeight, minHeight) : minHeight
}

export function shouldUpdateLayoutDelta(previous: number, incoming: number, threshold = 1): boolean {
  // Suppress sub-pixel layout thrashing (< 1px) that causes infinite Reanimated loops
  return Math.abs(previous - incoming) >= threshold
}

export function sanitizeHiddenTranslate(height: number, safeAreaBottom: number): number {
  const sanitizedHeight = Number.isFinite(height) ? Math.max(height, 0) : 0
  const sanitizedBottom = Number.isFinite(safeAreaBottom) ? Math.max(safeAreaBottom, 0) : 0
  return sanitizedHeight + sanitizedBottom
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Unsanitized layout propagation
const onLayout = (event: LayoutChangeEvent) => {
  const height = event.nativeEvent.layout.height
  // DANGER: If height is NaN or undefined, native transform crashes immediately
  translateY.value = withTiming(-height)
  // DANGER: Sub-pixel jitter (0.3px difference between layouts) triggers endless rerenders
  setContainerHeight(height)
}
```

**VERIFICATION METHOD**:
Unit testing with non-finite values and fuzz-testing the layout parser:
```typescript
describe('Layout Sanitization Invariant', () => {
  it('guarantees finite positive numbers for layout vectors', () => {
    expect(getMeasuredHeight(NaN)).toBe(MIN_ACCORDION_HEIGHT)
    expect(getMeasuredHeight(-50)).toBe(MIN_ACCORDION_HEIGHT)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:35:26.447Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798709726447",
    "title": "Guarded Layout Geometry Sanitization Before Transform Application",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "czy0729-bangumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1618d46f4cd979eb2160739676ac9b393d09dededc0e73f1848b652912b16523"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:35:26.447Z"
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
  "auth_token": "bbe91a90998a4695b0831cf9041c11d6c24e8bd2e8f9b5b3acb26f8f7f10a377"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
