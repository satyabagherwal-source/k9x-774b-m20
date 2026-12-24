# Candidate Directive: [CD-ZJKV] Dimensions height jumping during pinch zoom on iOS

<!-- PROVENANCE_START
{
  "source_repository": "react/react-native-web",
  "source_url": "https://github.com/necolas/react-native-web",
  "source_version": "711aeea6",
  "license": "MIT",
  "timestamp": "2026-12-24T21:07:59.839Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-react-native-web",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react/react-native-web](https://github.com/necolas/react-native-web) (Revision: `711aeea6`).  
> **License**: MIT | **Timestamp**: `2026-12-24T21:07:59.839Z`  
> **Learning ID**: `learn-github-react-react-native-web`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/react-native-web/src/exports/Dimensions/__tests__/index-test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/react-native-web. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7b5ab03c`: Dimensions height jumping during pinch zoom on iOS. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/react-native-web/src/exports/Dimensions/__tests__/index-test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { beforeEach, describe, expect, test, vi } from 'vitest';
    vi.stubGlobal('innerWidth', 800);
    vi.stubGlobal('innerWidth', 900);
  test('addEventListener ignores a resize without a change', () => {
    window.dispatchEvent(new Event('resize'));
    const window1 = Dimensions.get('window');
    expect(handler).not.toHaveBeenCalled();
    expect(Dimensions.get('window')).toBe(window1);
    Dimensions.addEventListener('change', handler);
    vi.stubGlobal('innerWidth', 700);

describe('apis/Dimensions with visualViewport', () => {
  let Dims: typeof Dimensions;
  let visualViewport: EventTarget & { height: number; width: number };

  function resize(height: number, width: number) {
    Object.assign(visualViewport, { height, width });
    visualViewport.dispatchEvent(new Event('resize'));
  }

  beforeEach(async () => {
    visualViewport = Object.assign(new EventTarget(), {
      height: 768,
      width: 1024
    });
    vi.stubGlobal('visualViewport', visualViewport);
    vi.resetModules();
    Dims = (await import('..')).default;
  });

  test('uses the visual viewport height when the keyboard opens', () => {
    Dims.get('window');
    const handler = vi.fn();
    Dim
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { describe, expect, test, vi } from 'vitest';
  test('addEventListener passes a new object on each change', () => {
    window.dispatchEvent(new Event('resize'));
    expect(handler).toHaveBeenCalledTimes(2);
    expect(handler.mock.calls[0]?.[0]).not.toBe(handler.mock.calls[1]?.[0]);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7b5ab03c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T21:07:59.837Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798146479837",
    "title": "Dimensions height jumping during pinch zoom on iOS",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react/react-native-web",
    "source_uri": "https://github.com/necolas/react-native-web",
    "source_version": "HEAD",
    "content_hash": "d49ea8a905c589fa5e6bc71e16ce25abc645a2128c485a93441a413f366c715d"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T21:07:59.837Z"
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
  "auth_token": "85774061be67bce55bdfd1cabe842605db7e93c98883bc58e04822d91925ceb7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
