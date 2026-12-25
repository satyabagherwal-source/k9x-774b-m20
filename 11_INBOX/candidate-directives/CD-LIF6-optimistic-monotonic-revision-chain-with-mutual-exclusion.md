# Candidate Directive: [CD-LIF6] Optimistic Monotonic Revision Chain with Mutual Exclusion

<!-- PROVENANCE_START
{
  "source_repository": "xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_url": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_version": "cbe40a15",
  "license": "MIT",
  "timestamp": "2026-12-25T10:28:54.018Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingrui7878-crypto-lokospace-ai-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop) (Revision: `cbe40a15`).  
> **License**: MIT | **Timestamp**: `2026-12-25T10:28:54.018Z`  
> **Learning ID**: `learn-github-xingrui7878-crypto-lokospace-ai-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Every persistent mutation of transactional state across decoupled host-plugin boundaries MUST supply a monotonically increasing `revision` token. The host storage engine MUST verify `op.revision === current.revision`, execute the write under a serialized promise chain, verify post-write consistency via round-trip serialization comparison, and bump `revision` by exactly 1. If the revision mismatch occurs, the engine MUST abort without modifying state and return an explicit collision outcome.

**WHY**:
Concurrent UI sessions, background agent tasks, and mobile relays submitting updates to the same business entity (such as trade quotes or weekly plans) cause silent data loss if writes are processed non-atomically. Blind writes overwrite intermediary edits, resulting in state divergence between client memory and host persistence.

**WHEN TO APPLY**:
Apply to all IPC, RPC, LocalStorage, or SQLite persistence boundaries where multiple decoupled processes or UI tabs mutate shared documents.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from examples/loko-weekly-work/src/host.ts
let queue = Promise.resolve();

async function handleMonotonicSave<T extends { revision: number }>(
  key: string,
  incomingRevision: number,
  newItems: unknown,
  storage: { get: (k: string) => Promise<T | null>; set: (k: string, v: T) => Promise<void> }
): Promise<{ status: "ready" | "failed" | "pending"; value?: T; message?: string }> {
  // Chain through sequential queue to eliminate TOCTOU races in Node event loop
  const execution = queue.then(async () => {
    const current = (await storage.get(key)) ?? ({ revision: 0 } as T);
    
    // Strict optimistic concurrency check
    if (incomingRevision !== current.revision) {
      return {
        status: "failed" as const,
        message: "草稿已有新版。请先复制要保留的修改，再重读原稿。",
      };
    }

    const nextDraft = {
      ...current,
      revision: incomingRevision + 1,
      items: newItems,
    };

    await storage.set(key, nextDraft);

    // Verify round-trip persistence integrity
    const stored = await storage.get(key);
    if (JSON.stringify(stored) !== JSON.stringify(nextDraft)) {
      return {
        status: "pending" as const,
        message: "暂时查不到完整的保存结果，请先重新读取。",
      };
    }

    return { status: "ready" as const, value: stored };
  });

  // Always settle queue to avoid unhandled rejection lockouts
  queue = execution.then(() => undefined, () => undefined);
  return await execution;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Unprotected async read-then-write creating race conditions
async function unsafeSave(key: string, data: any) {
  const current = await storage.get(key);
  // TOCTOU Window: Another event loop turn can mutate storage before next line resolves
  await storage.set(key, { ...current, ...data });
}
```

**VERIFICATION METHOD**:
Simulate concurrent writes using `Promise.all` with identical starting revisions; verify that exactly one write succeeds, the subsequent writes return `status: 'failed'`, and the final stored revision equals `startRevision + 1`:
```typescript
const [res1, res2] = await Promise.all([
  saveHandler({ revision: 0, items: ["A"] }),
  saveHandler({ revision: 0, items: ["B"] })
]);
assert.ok((res1.status === "ready" && res2.status === "failed") || 
          (res2.status === "ready" && res1.status === "failed"));
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:28:54.017Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194534017",
    "title": "Optimistic Monotonic Revision Chain with Mutual Exclusion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_uri": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_version": "HEAD",
    "content_hash": "ab6024e8af1fe923a7b1d1a629591bbe1285b6c0f9e7b5ffe7157a6374278b24"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:28:54.017Z"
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
  "auth_token": "d48376b2a0febc2f7ab03a2a2f7a04c1fb823b799c73eec12d46a9aa41448277"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
