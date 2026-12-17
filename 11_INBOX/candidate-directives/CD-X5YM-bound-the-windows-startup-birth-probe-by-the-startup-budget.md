# Candidate Directive: [CD-X5YM] bound the Windows startup birth probe by the startup budget

<!-- PROVENANCE_START
{
  "source_repository": "callstack/agent-device",
  "source_url": "https://github.com/callstack/agent-device",
  "source_version": "ca2c57c3",
  "license": "MIT",
  "timestamp": "2026-12-17T07:08:38.638Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-agent-device",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/agent-device](https://github.com/callstack/agent-device) (Revision: `ca2c57c3`).  
> **License**: MIT | **Timestamp**: `2026-12-17T07:08:38.638Z`  
> **Learning ID**: `learn-github-callstack-agent-device`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20f49e57`: daemon): bound the Windows startup birth probe by the startup budget. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { DAEMON_STARTUP_EXIT_CODES } from '@agent-device/daemon-contracts/daemon-registration-owner';
    const probeSignals = new Map<number, AbortSignal | undefined>();
    const probeCancelled = (pid: number) => probeSignals.get(pid)?.aborted === true;
      .mockImplementation((pid: number, options) => {
        probeSignals.set(pid, (options as { signal?: AbortSignal } | undefined)?.signal);
        return birth.promise;
      });
      // The probe asks within the startup's remaining window, capped at the identity read's
      // eight-second budget: 5,000 total with 0 ms elapsed, then 1,800 ms left after spawn.
      const budgetFor = { 0: 5_000, 3_200: 2_000 }[spawnElapsedMs];
      assert.deepEqual(readBirth.mock.calls, [
        [child.pid, { timeoutMs: budgetFor, signal: probeSignals.get(child.pid) }],
      ]);
      // Ready means the probe is spent: a successful start cancels its CIM query at once.
      assert.equal(probeCancelled(child!.pid), true);
  // The probe asked within the startup's remaining window: 5,000 total, 1,800 ms left at spawn.
  const [askedPid, askedOptions] = readBirth.mock.calls[0] as [
    number,
    { timeoutMs?: number; signal?: AbortSignal 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import {
  createOwnedReplayStateDir,
  DAEMON_STARTUP_EXIT_CODES,
  launchDaemonProcess,
  stopAndRetireDaemon,
} from '@agent-device/daemon-contracts/daemon-registration-owner';
      .mockReturnValueOnce(birth.promise);
      assert.deepEqual(readBirth.mock.calls, [[child.pid, 2_000]]);
  assert.deepEqual(readBirth.mock.calls[0], [child?.pid, 2_000]);
test('Windows retirement discards a probe result after the monitored child exits', async () => {
  const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-exit-during-birth-'));
  const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
  vi.spyOn(hostProcess, 'readProcessIdentityFacts').mockReturnValueOnce(birth.promise);
  const exit = Promise.withResolvers<void>();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20f49e57` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T07:08:38.636Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797491318636",
    "title": "bound the Windows startup birth probe by the startup budget",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/agent-device",
    "source_uri": "https://github.com/callstack/agent-device",
    "source_version": "HEAD",
    "content_hash": "453516a2677a9233951bff7eb634fdadd414301ae2188d1911daeac6d1e84b05"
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
        "Harvested/verified timestamp recorded: 2026-12-17T07:08:38.636Z"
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
  "auth_token": "4352c1a2159c07e708a37528a56d3e271169c22b3c215d547994549900106ec4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
