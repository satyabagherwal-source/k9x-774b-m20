# Candidate Directive: [CD-LQ7P] Two-Phase Pre-allocated Resource Creation with Idempotent Compensation

<!-- PROVENANCE_START
{
  "source_repository": "flyhero/antumi",
  "source_url": "https://github.com/flyhero/antumi",
  "source_version": "0ab9981c",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T10:29:04.117Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flyhero-antumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero/antumi](https://github.com/flyhero/antumi) (Revision: `0ab9981c`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T10:29:04.117Z`  
> **Learning ID**: `learn-github-flyhero-antumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an orchestration service exposes a resource-creation API that allocates disk space, database records, and background child processes or pipes, the service **MUST** pre-allocate an immutable identifier (UUID) prior to calling upstream initializers, and **MUST** guarantee atomic compensation (rollback of DB records and cleanup of empty scratch workspaces) via an isolated teardown method if process launch or authentication handshake rejects. Upstream processes that fail to confirm a clean stop **MUST NOT** have their tracking records dropped if dropping leaves dangling unmanaged OS processes.

**WHY**:
In asynchronous process orchestration (e.g., launching an external agent CLI or RPC server), creating database records and disk workspaces before the child process signals readiness creates zombie states if initialization fails (e.g., CLI not authenticated, binary missing). If the client caller is an unprivileged plugin or external consumer, failing to rollback leaves empty, orphaned items in the user interface and disk pollution. Conversely, blindly removing records when a process refuses to terminate leads to unmanaged runaway processes.

**WHEN TO APPLY**:
Apply in any system where a software entity controls external OS processes, virtual machines, database records, and local directories simultaneously (daemons, agent orchestrators, workspace managers).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/conversation-service.ts and packages/core/src/plugin-conversations.ts
import { randomUUID } from 'node:crypto'
import { rmdir } from 'node:fs/promises'
import path from 'node:path'

export class SafeOrchestrationHost {
  async handlePluginCreateConversation(
    manifest: { id: string },
    createParams: ConversationParams
  ): Promise<CreateResult> {
    // 1. Pre-allocate ID so caller scope owns the compensation target
    const id = randomUUID()

    try {
      const created = await this.chats.create(
        createParams.kind,
        createParams.projects,
        createParams.isBypass,
        { ...createParams.options, plugin: manifest.id },
        null,
        id // Pass pre-allocated ID to downstream pipeline
      )
      return { ok: true, conversation: created }
    } catch (error: unknown) {
      // 2. Catch failure and execute compensation with guaranteed non-leaking logger
      await this.chats.discardFailed(id).catch((failure: unknown) => {
        console.error(
          `[core] Failed to rollback orphaned conversation ${id} for plugin ${manifest.id}:`,
          failure
        )
      })
      // 3. Re-throw original domain error to preserve upstream diagnostic context
      throw error
    }
  }
}

export class SafeConversationStore {
  // Compensation handler
  async discardFailed(id: string): Promise<void> {
    const current = this.store.get(id)
    // CRITICAL GUARD: Never discard if the process actually initialized and claims the session,
    // unless it is confirmed to be an abandoned launch.
    if (current?.sessionId && !this.store.pendingLaunch(id)) {
      return
    }

    if (current) {
      await this.delete(id)
    }

    // Clean up empty directories from the bottom up without throwing on missing paths
    const directory = path.join(this.sessionsRoot, id)
    await rmdir(path.join(directory, 'workspace')).catch(() => {})
    await rmdir(directory).catch(() => {})
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Post-allocating IDs, swallowing errors, or unlinking live process handles
async function badCreateConversation(pluginId: string, params: any) {
  try {
    // BUG: ID is generated deep inside, unknown to outer failure block
    const conv = await db.insertConversation(params)
    // If spawn fails, DB has an orphaned row, folder remains on disk
    const proc = await spawnChildAgent(params)
    conv.sessionId = proc.id
    return conv
  } catch (err) {
    // ANTI-PATTERN: Blind deletion without verifying if a background process actually started
    // Or doing nothing: leaves ghost rows in the UI that the user cannot interact with.
    throw new Error('Failed to create')
  }
}
```

**VERIFICATION METHOD**:
Inject a mock daemon that emits an initialization error (e.g., JSON-RPC code `-32603: not signed in`) immediately upon connection. Execute the creation call through the client wrapper. Assert that:
1. The returned Promise resolves/rejects with the exact failure code (`chat-start-failed`).
2. The internal storage `list()` returns an empty array `[]`.
3. The filesystem helper `readdirSync(sessionDir)` returns an empty array.
4. If the process remains running, assert that `discardFailed` exits early and does not detach the process record.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:04.115Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194544115",
    "title": "Two-Phase Pre-allocated Resource Creation with Idempotent Compensation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero/antumi",
    "source_uri": "https://github.com/flyhero/antumi",
    "source_version": "HEAD",
    "content_hash": "270960b1f4e8625b44eb840d9522af97018e1fbb73b3077aff87a67255b92ebe"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:04.115Z"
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
  "auth_token": "c10ac2c8ec052e0b8dbdb9df1105689b2f15156826c55ece9775abe221208f7a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
