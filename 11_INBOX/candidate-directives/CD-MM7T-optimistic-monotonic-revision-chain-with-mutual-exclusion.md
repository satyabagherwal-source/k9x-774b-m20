# Candidate Directive: [CD-MM7T] Optimistic Monotonic Revision Chain with Mutual Exclusion

<!-- PROVENANCE_START
{
  "source_repository": "xingrui7878-crypto-lokospace-ai-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:45.400Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingrui7878-crypto-lokospace-ai-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingrui7878-crypto-lokospace-ai-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:45.400Z`  
> **Learning ID**: `LEARN-EVO-xingrui7878-crypto-lokospace-ai-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:45.592Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194585592",
    "title": "Optimistic Monotonic Revision Chain with Mutual Exclusion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto-lokospace-ai-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1e793da0b7cdabe33d284ac1072f824e61a5a301c2c91f519613304ea962cc2b"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:45.592Z"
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
  "auth_token": "fa3e717f933d74f6c882b193a115760a8e29b3f3ab20b95093aedaaf6ce7139d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
