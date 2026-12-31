# Candidate Directive: [CD-9YM9] Guarded Layout Geometry Sanitization Before Transform Application

<!-- PROVENANCE_START
{
  "source_repository": "czy0729/Bangumi",
  "source_url": "https://github.com/czy0729/Bangumi",
  "source_version": "624b3eb7",
  "license": "MIT",
  "timestamp": "2026-12-31T09:33:57.249Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-czy0729-bangumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [czy0729/Bangumi](https://github.com/czy0729/Bangumi) (Revision: `624b3eb7`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:33:57.249Z`  
> **Learning ID**: `learn-github-czy0729-bangumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    expect(getMeasuredHeight(Infinity)).toBe(MIN_ACCORDION_HEIGHT)
    expect(sanitizeHiddenTranslate(NaN, undefined as unknown as number)).toBe(0)
  })
})
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:33:57.248Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798709637248",
    "title": "Guarded Layout Geometry Sanitization Before Transform Application",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "czy0729/Bangumi",
    "source_uri": "https://github.com/czy0729/Bangumi",
    "source_version": "HEAD",
    "content_hash": "4cdcadb023ce3fff16c7b528c0651876339a26ee41b362f97d26e94f901c80a6"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:33:57.249Z"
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
  "auth_token": "5b2a14f3ba7da160af9fb9f46a27c9513bc102a402c1bb5bfeb783335861a8ad"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
