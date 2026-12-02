# Candidate Directive: [CD-E9SN] 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered

<!-- PROVENANCE_START
{
  "source_repository": "LibreChat-AI/LibreChat",
  "source_url": "https://github.com/LibreChat-AI/LibreChat",
  "source_version": "bb99552a",
  "license": "MIT",
  "timestamp": "2026-12-02T14:38:47.063Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-librechat-ai-librechat",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) (Revision: `bb99552a`).  
> **License**: MIT | **Timestamp**: `2026-12-02T14:38:47.063Z`  
> **Learning ID**: `learn-github-librechat-ai-librechat`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/api/src/agents/events/github/app.spec.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in LibreChat-AI/LibreChat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b2c8a9af`: 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/api/src/agents/events/github/app.spec.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
          { id: '7001', guid: listed.guid, at, status: 502, again: false },
          { id: '7002', guid: listed.guid, at, status: 202, again: true },
  it('keeps an id past 2^53 exactly as GitHub wrote it', async () => {
    const id = '3857169343074795521';
    const text = JSON.stringify([listed]).replace('"id":7001', `"id":${id}`);
    const { app } = harness({
      permission: () =>
        new Response(text, { status: 200, headers: { 'content-type': 'application/json' } }),
    });
    const reply = await app.deliveries();
    expect(reply.ok && reply.value.items.map((item) => item.id)).toEqual([id]);
    expect(String(JSON.parse(text)[0].id)).not.toBe(id);
  });

  it('asks for an attempt past 2^53 by its exact digits', async () => {
    const { app, calls } = harness({ permission: () => json({}, 202) });
    await expect(app.redeliver('3857169343074795521')).resolves.toEqual({ ok: true, value: true });
    expect(calls[0].url).toBe(
      'https://api.github.com/app/hook/deliveries/3857169343074795521/attempts',
    );
  });

    ['an id written as text', [{ ...listed, id: '7001' }]],
    ['an id that is not an integer', [{ ...listed, id: 7001.5 }]],
    ['an id that is no
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
          { id: 7001, guid: listed.guid, at, status: 502, again: false },
          { id: 7002, guid: listed.guid, at, status: 202, again: true },
    ['an id that is not a positive integer', [{ ...listed, id: '7001' }]],
    await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: true });
      await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: false });
    for (const id of [0, -1, 1.5, Number.NaN]) {
    await expect(app.redeliver(7001)).resolves.toEqual({ ok: false, error: { code } });
    await expect(app.redeliver(7001)).resolves.toEqual(limited);
    await ou
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b2c8a9af` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T14:38:47.060Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796222327060",
    "title": "🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "LibreChat-AI/LibreChat",
    "source_uri": "https://github.com/LibreChat-AI/LibreChat",
    "source_version": "HEAD",
    "content_hash": "c2c673a7abc6907b88baacaefc5378b81708faa7dc0abc62661c41e546545e1c"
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
        "Harvested/verified timestamp recorded: 2026-12-02T14:38:47.060Z"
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
  "auth_token": "0c5bef135e764b545104ba5f289165392cecb8bc994dd8659b50a3bc2568737b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
