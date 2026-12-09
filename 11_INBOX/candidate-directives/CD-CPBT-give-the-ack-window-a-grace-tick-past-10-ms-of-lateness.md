# Candidate Directive: [CD-CPBT] Give the ack window a grace tick past 10 ms of lateness

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs/storybook",
  "source_url": "https://github.com/storybookjs/storybook",
  "source_version": "8de8df39",
  "license": "MIT",
  "timestamp": "2026-12-09T09:55:19.481Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-storybookjs-storybook",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs/storybook](https://github.com/storybookjs/storybook) (Revision: `8de8df39`).  
> **License**: MIT | **Timestamp**: `2026-12-09T09:55:19.481Z`  
> **Learning ID**: `learn-github-storybookjs-storybook`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `code/core/src/shared/open-service/service-command-transport.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `939d1eee`: Core: Give the ack window a grace tick past 10 ms of lateness. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/core/src/shared/open-service/service-command-transport.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    { name: 'from the start of the window', blocks: [[0, 400]], ackSentAtMs: 100 },
    { name: 'over the end of the window', blocks: [[260, 700]], ackSentAtMs: 270 },
    { name: 'until just after the end of the window', blocks: [[260, 340]], ackSentAtMs: 270 },
    {
      name: 'several times in a row',
      blocks: [
        [0, 200],
        [280, 400],
        [420, 520],
      ],
      ackSentAtMs: 430,
    },
  ])('resolves when the requester is blocked $name', async ({ blocks, ackSentAtMs }) => {
    // `jump` blocks the thread: timers due meanwhile fire once, late, when the block ends.
    const { clock } = setTimeout as unknown as { clock: { jump: (ms: number) => void } };
    const startedAt = Date.now();

    for (const [blockStartMs, blockEndMs] of blocks) {
      await vi.advanceTimersByTimeAsync(blockStartMs - (Date.now() - startedAt));
      clock.jump(blockEndMs - blockStartMs);
      if (ackSentAtMs >= blockStartMs && ackSentAtMs < blockEndMs) {
        // The ack sent during the block is forwarded (manager -> preview) by a task that only starts
        // once the block is over, after the window's overdue tick has run.
        setTimeout(() => {
          chann
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    { name: 'from the start of the window', blockAtMs: 0 },
    { name: 'over the end of the window', blockAtMs: REMOTE_COMMAND_ACK_TIMEOUT_MS - 10 },
  ])('resolves when the requester is blocked $name', async ({ blockAtMs }) => {
    const blockMs = 400;
    await vi.advanceTimersByTimeAsync(blockAtMs);

    // Fake timers cannot block the thread: jump the wall clock (pending timers keep their relative
    // order), and queue the ack that arrived during the block right behind the window's deadline.
    vi.setSystemTime(Date.now() + blockMs);
    const ackDelayMs = REMOTE_COMMAND_ACK_TIMEOUT_MS - blockAtMs;
    setTimeout(() => {
      channel.emitExternal(SERVICE_COMMAND_ACK, {
        serviceId: remoteOnlyServiceDef.id,
        callId,
        runtimeId: 'peer',
      });
    }, ackDelayMs);

    await vi.advanceTimersByTimeAsync(ackDelayMs);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `939d1eee` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:55:19.478Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796810119478",
    "title": "Give the ack window a grace tick past 10 ms of lateness",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "storybookjs/storybook",
    "source_uri": "https://github.com/storybookjs/storybook",
    "source_version": "HEAD",
    "content_hash": "4a9298f6951608ec0268584e0f8f69e36093603b7ea6f8da4c814cfc7815c019"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:55:19.479Z"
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
  "auth_token": "b9818fa80bd06d77ed1aa8121d813757705628182009edc173eb981fb06f3de4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
