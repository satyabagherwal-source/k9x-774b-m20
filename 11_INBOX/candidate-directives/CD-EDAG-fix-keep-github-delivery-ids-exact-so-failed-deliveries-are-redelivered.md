# Candidate Directive: [CD-EDAG] 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered

<!-- PROVENANCE_START
{
  "source_repository": "librechat-ai-librechat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T14:38:51.411Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-librechat-ai-librechat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [librechat-ai-librechat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T14:38:51.411Z`  
> **Learning ID**: `LEARN-EVO-librechat-ai-librechat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T14:38:51.587Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796222331587",
    "title": "🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "librechat-ai-librechat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92a6aeb504d44d5d3e738d569c77546d82335c0ca90818c312597030593647cb"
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
        "Harvested/verified timestamp recorded: 2026-12-02T14:38:51.588Z"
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
  "auth_token": "7e9aee38597f876c35f5da0d6e1367b110f23cb3ccd4008cb990c52cf6ece573"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
