# Candidate Directive: [CD-5XF5] IPC Worker Re-entrancy Lock Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "3ac2d86a",
  "license": "MIT",
  "timestamp": "2026-12-15T01:36:11.633Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `3ac2d86a`).  
> **License**: MIT | **Timestamp**: `2026-12-15T01:36:11.633Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Child processes listening on parent IPC channels (`process.on('message')`) MUST maintain an explicit execution mutex (`busy = true`). If a new request arrives while a prior asynchronous command is inflight, the worker MUST immediately reject or queue the command and MUST NOT interleave state mutations or concurrent tool invocations.

**WHY**:
Parent orchestrators may send status, probe, or run commands asynchronously. If the worker does not guard its async message handler, overlapping `message` events mutate shared instance variables (`this.db`, internal state buffers, or tool clients) simultaneously, causing state corruption, lost database transactions, or deadlocks in child execution threads.

**WHEN TO APPLY**:
All Node.js child processes spawned via `child_process.fork()` that handle asynchronous IPC protocols.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from benchmarks/collective-learning/node-worker.ts
let busy = false;

process.on("message", async (raw: unknown) => {
  const message = raw as {
    type: string;
    id: string;
    method: string;
    input: Record<string, unknown>;
  };

  if (message.type !== "request") return;

  if (busy) {
    process.send!({
      type: "response",
      id: message.id,
      error: "Worker already executing: re-entrancy violation rejected",
    });
    return;
  }

  busy = true;
  try {
    const result = await executeMethod(message.method, message.input);
    process.send!({ type: "response", id: message.id, result });
  } catch (error) {
    process.send!({ type: "response", id: message.id, error: String(error) });
  } finally {
    busy = false; // Guaranteed release in finally block
  }
});
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Unguarded concurrent message processing
process.on("message", async (msg: any) => {
  // If parent sends two rapid requests, both run concurrently on the same worker!
  const res = await statefulDbCall(msg.input);
  process.send({ id: msg.id, res });
});
```

**VERIFICATION METHOD**:
Static analysis rule or unit test that triggers two overlapping IPC messages and asserts the second yields `error: "Worker already executing"`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T01:36:11.633Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797298571633",
    "title": "IPC Worker Re-entrancy Lock Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "50c2eca5a9ee79f8bbc732c53615a4a03f54d76d54c85cd6032602c0583708fc"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T01:36:11.633Z"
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
  "auth_token": "c99b6648872acac0cb80361cc2caba8c3e2f57a05ef0256f3a37c473eaa12f69"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
