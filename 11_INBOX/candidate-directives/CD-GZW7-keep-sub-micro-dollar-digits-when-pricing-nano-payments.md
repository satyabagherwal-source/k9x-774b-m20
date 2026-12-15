# Candidate Directive: [CD-GZW7] keep sub-micro-dollar digits when pricing Nano payments

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "dafef7ba",
  "license": "MIT",
  "timestamp": "2026-12-15T00:48:48.824Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `dafef7ba`).  
> **License**: MIT | **Timestamp**: `2026-12-15T00:48:48.824Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain C

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/services/nano-verify.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dafef7ba`: a2a): keep sub-micro-dollar digits when pricing Nano payments. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/services/nano-verify.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:

  // 1 USD = 1 XNO = 10^30 raw.
  const ONE_XNO = "1000000000000000000000000000000";

  it("keeps price digits below a micro-dollar", () => {
    expect(usdToRaw(0.0000014, ONE_XNO)).toBe(1_400_000_000_000_000_000_000_000n);
    expect(usdToRaw(0.0000004, ONE_XNO)).toBe(400_000_000_000_000_000_000_000n);
    expect(usdToRaw(1.5e-7, ONE_XNO)).toBe(150_000_000_000_000_000_000_000n);
  });

  it("rounds a fraction of a raw up, never down to zero", () => {
    expect(usdToRaw(0.0000001, "3")).toBe(1n);
    expect(usdToRaw(0.0000014, "1")).toBe(1n);
  });

  it("does not add a raw unit for float noise in the price", () => {
    // 0.07 * 1e6 === 70000.00000000001 and 0.29 * 1e6 === 289999.99999999994 as floats.
    expect(usdToRaw(0.07, "1000000")).toBe(70_000n);
    expect(usdToRaw(0.29, "1000000")).toBe(290_000n);
    expect(usdToRaw(12, "5")).toBe(60n);
    expect(usdToRaw(0, ONE_XNO)).toBe(0n);
    expect(usdToRaw(1e21, "1")).toBe(1_000_000_000_000_000_000_000n);
  });

  it("refuses a negative or non-finite price", () => {
    expect(() => usdToRaw(-0.05, ONE_XNO)).toThrow(RangeError);
    expect(() => usdToRaw(Number.NaN, ONE_XNO)).toThrow(RangeError);
    expect(() => usdToRaw(N
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dafef7ba` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T00:48:48.822Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797295728822",
    "title": "keep sub-micro-dollar digits when pricing Nano payments",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "ec9a51c7aafd47424913983fc1c9dba1b4c8e6f55aeef12e47e66f080c08914b"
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
        "Harvested/verified timestamp recorded: 2026-12-15T00:48:48.822Z"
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
  "auth_token": "b268d931592ee542e11a4debd8dac02e4471edecd4f871007cb293ccc184afbb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
