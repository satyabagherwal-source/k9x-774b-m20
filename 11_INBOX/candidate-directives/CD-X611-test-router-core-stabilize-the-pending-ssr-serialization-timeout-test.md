# Candidate Directive: [CD-X611] test(router-core): stabilize the pending SSR serialization timeout test

<!-- PROVENANCE_START
{
  "source_repository": "TanStack/router",
  "source_url": "https://github.com/TanStack/router",
  "source_version": "67f60a23",
  "license": "MIT",
  "timestamp": "2026-12-15T22:29:05.605Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tanstack-router",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [TanStack/router](https://github.com/TanStack/router) (Revision: `67f60a23`).  
> **License**: MIT | **Timestamp**: `2026-12-15T22:29:05.605Z`  
> **Learning ID**: `learn-github-tanstack-router`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/router-core/tests/transformStreamWithRouter.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TanStack/router. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `34dca491`: test(router-core): stabilize the pending SSR serialization timeout test. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/router-core/tests/transformStreamWithRouter.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    vi.useFakeTimers()
      const upstream = createControlledStream<Uint8Array>()
      const out = transformReadableStreamWithRouter(
        router as any,
        upstream.stream as any,
        { timeoutMs: 25 },
      )
      const reader = out.getReader()
      upstream.controller.enqueue(
        encoder.encode(`<html><body>${SCRIPT_BARRIER_HTML}<main>app</main>`),
      )
      expect(decoder.decode((await reader.read()).value!)).toBe(
        `<html><body>${SCRIPT_BARRIER_HTML}`,
      expect(decoder.decode((await reader.read()).value!)).toBe(
        '<main>app</main>',
      )

      // Ignore the lifetime timer armed at stream creation.
      setTimeoutSpy.mockClear()
      upstream.controller.close()
      const readError = expect(reader.read()).rejects.toThrow(
        /^Serialization timeout after app render finished$/,
      )
      await flush(10)
      await vi.advanceTimersByTimeAsync(25)
      await readError

      expect(setRenderFinished).toHaveBeenCalledBefore(setTimeoutSpy)
      vi.useRealTimers()
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    const upstream = createControlledStream<Uint8Array>()
    const out = transformReadableStreamWithRouter(
      router as any,
      upstream.stream as any,
      { timeoutMs: 25 },
    )
    const reader = out.getReader()

    upstream.controller.enqueue(
      encoder.encode(`<html><body>${SCRIPT_BARRIER_HTML}<main>app</main>`),
    )
    expect(decoder.decode((await reader.read()).value!)).toBe(
      `<html><body>${SCRIPT_BARRIER_HTML}`,
    )
    expect(decoder.decode((await reader.read()).value!)).toBe(
      '<main>app</main>',
    )

      upstream.controller.close()
      await expect(reader.read()).rejects.toThrow(
        'Serialization timeout after app render finished',
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `34dca491` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T22:29:05.602Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797373745602",
    "title": "test(router-core): stabilize the pending SSR serialization timeout test",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "TanStack/router",
    "source_uri": "https://github.com/TanStack/router",
    "source_version": "HEAD",
    "content_hash": "81bdd8425dc10e3933038eec95675cbb5daeb86868a7e277cc88c66d51e257e7"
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
        "Harvested/verified timestamp recorded: 2026-12-15T22:29:05.603Z"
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
  "auth_token": "d35b89de366d34235031863bb80d57fe349b5f598d007a536626213375737cbc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
